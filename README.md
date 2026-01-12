# Smart-meter-ESP32-ETH-WiFi
#include <WiFi.h>
#include <Ethernet.h>
#include <EthernetClient.h>
#include <WebServer.h>
#include <SPI.h>
#include <PubSubClient.h>
#include <EEPROM.h>
#include <ArduinoJson.h>

// =========================================================
// === 1. DUAL CONNECTIVITY & FAILOVER CONFIG ===
// =========================================================

// Default WiFi credentials (used ONLY if EEPROM is empty)
const char* default_wifi_ssid = "SW_TECH";
const char* default_wifi_password = "@tech2020";

// Ethernet MAC Address
byte mac[] = { 0xDE, 0xAD, 0xBE, 0xEF, 0xFE, 0xED };

// -----------------------------------------------------------------
// === W5500 PIN CONFIGURATION (REMAPED TO AVOID RELAY CONFLICTS) ===
// -----------------------------------------------------------------

// NEW: W5500 SPI Bus Pins (VSPI)
#define W5500_SCK  22  // Remapped from 18 (Relay 2)
#define W5500_MISO 26  // Remapped from 19 (Relay 1)
#define W5500_MOSI 23  // Kept at 23

// W5500 Control Pins
#define ETH_CS_PIN 25  // Remapped from 5 (Relay 4)
#define ETH_RST_PIN 21 // Kept at 21

// AP CONFIG (Used if no WiFi is configured in EEPROM)
const char* ap_ssid = "SW_Meeting";
const char* ap_password = ""; // Open network

// Connection state variables
enum ConnectionType { NONE, WIFI, ETHERNET };
ConnectionType activeConnection = NONE;
bool ethConnected = false;
bool wifiConnected = false;

// Performance monitoring
unsigned long wifiLastCheck = 0;
unsigned long ethLastCheck = 0;
const long checkInterval = 5000; // Check every 5 seconds
int wifiRSSI = 0;

// Flag to enable/disable automatic failover (Start in AUTO)
bool autoFailoverEnabled = true;

// =========================================================
// === 2. MQTT RELAY CONTROLLER CONFIG ===
// =========================================================

// EEPROM CONFIG
#define EEPROM_SIZE 1024
struct Config {
  char ssid[32];
  char password[64];
  char mqtt_server[64];
  char mqtt_user[32];
  char mqtt_pass[32];
  char topic1[32];
  char topic2[32];
  char topic3[32];
  char topic4[32];
  int mqtt_port;
  bool configured;
};

Config config;

// ---------------------------------------------
// === RELAY PINS (PCB FIXED - DO NOT CHANGE) ===
// ---------------------------------------------
#define RELAY1 19 
#define RELAY2 18 
#define RELAY3 17
#define RELAY4 5  

// Clients and Server
WiFiClient wifiClient;
EthernetClient ethClient;
PubSubClient client(wifiClient); 
WebServer server(80); // Global WebServer declaration

// Pointer to track the active network client in PubSubClient
Client* activeNetClient = nullptr; 

// MQTT Topics
String topic_cmnd1, topic_cmnd2, topic_cmnd3, topic_cmnd4;
String topic_cmnd1_lower, topic_cmnd2_lower, topic_cmnd3_lower, topic_cmnd4_lower;
String topic_tele1, topic_tele2, topic_tele3, topic_tele4;
String topic_stat1, topic_stat2, topic_stat3, topic_stat4;
String topic_lwt1, topic_lwt2, topic_lwt3, topic_lwt4;

bool isAPMode = false; 

// Timing variables
unsigned long lastStatusPublish = 0;
const unsigned long STATUS_INTERVAL = 10000; // 10 seconds
unsigned long wifiConnectStartTime = 0;
const unsigned long WIFI_CONNECT_TIMEOUT = 30000; // 30 seconds timeout


// =========================================================
// === 3. FUNCTION PROTOTYPES ===
// =========================================================

void updateTopics();
void loadConfig();
void saveConfig();
bool connectToWiFi();
void startAPMode();
void initEthernet();
void checkWiFiConnection();
void checkEthernetConnection();
void manageFailover();
void switchMQTTClient(); 
void publishRelayChangeStatus(int relay, bool state);
void setRelay(int relay, bool state);
void publishDeviceStatus();
void callback(char* topic, byte* message, unsigned int length);
void reconnect();
void setupWebUI();
void handleRoot();
void handleWifiConfig();
void handleTopicConfig();
void handleNotFound();
void handleRelayRoute(int relay, bool state);
void handleRelayControl(int relay, bool state);
void handleAllRelays(bool state);
void handleRestart();


// =========================================================
// === 4. SETUP AND LOOP ===
// =========================================================

void setup() {
    Serial.begin(115200);
    Serial.println("\n=== ESP32 Dual Connectivity & MQTT Relay Controller ===");
    Serial.println("--- W5500 SPI PINS REMAPPED FOR RELAY SAFETY ---");

    // Relay Pin Initialization
    pinMode(RELAY1, OUTPUT);
    pinMode(RELAY2, OUTPUT);
    pinMode(RELAY3, OUTPUT);
    pinMode(RELAY4, OUTPUT);
    digitalWrite(RELAY1, LOW); // Start OFF
    digitalWrite(RELAY2, LOW);
    digitalWrite(RELAY3, LOW);
    digitalWrite(RELAY4, LOW);

    // Load configuration from EEPROM
    loadConfig();

    // Check if configuration exists
    if (!config.configured || strlen(config.ssid) == 0) {
        Serial.println("No WiFi config found. Starting in AP mode.");
        isAPMode = true;
        startAPMode();
    } else {
        // Initialize Ethernet reset pin
        pinMode(ETH_RST_PIN, OUTPUT);
        digitalWrite(ETH_RST_PIN, HIGH);
        delay(250);
        digitalWrite(ETH_RST_PIN, LOW);
        delay(250);
        digitalWrite(ETH_RST_PIN, HIGH);
        delay(250);

        // Initialize connections - both Ethernet and WiFi
        initEthernet(); // Primary connection 
        
        // Try to connect to WiFi
        if (connectToWiFi()) {
            isAPMode = false;
        } else {
            // If WiFi fails but Ethernet is connected, continue with Ethernet
            if (ethConnected) {
                isAPMode = false;
            } else {
                // No connections, start AP mode
                isAPMode = true;
                startAPMode();
            }
        }

        // Set the MQTT Server and Callback
        client.setServer(config.mqtt_server, config.mqtt_port);
        client.setCallback(callback);
        
        // IMPORTANT: Increase buffer size to handle larger JSON payloads
        client.setBufferSize(2048);

        // Choose the correct client 
        switchMQTTClient(); 
    }

    setupWebUI();
}

void loop() {
    // Handle web server requests
    server.handleClient();

    if (isAPMode) {
        return;
    }
    
    // --- Failover Logic and Status Checks ---
    unsigned long currentMillis = millis();

    // Monitor connections periodically
    if (currentMillis - wifiLastCheck >= checkInterval) {
        checkWiFiConnection();
        wifiLastCheck = currentMillis;
    }

    if (currentMillis - ethLastCheck >= checkInterval) {
        checkEthernetConnection();
        ethLastCheck = currentMillis;
    }

    if (autoFailoverEnabled) {
        manageFailover();
    }
    
    // --- MQTT Logic ---

    // Check if the active connection has changed and update the PubSubClient
    if ((activeConnection == ETHERNET && activeNetClient != &ethClient) || 
        (activeConnection == WIFI && activeNetClient != &wifiClient)) {
        switchMQTTClient();
    }
    
    if (activeConnection != NONE) {
        if (!client.connected()) {
            reconnect();
        }
        client.loop();

        // Publish periodic status
        if (currentMillis - lastStatusPublish >= STATUS_INTERVAL) {
            publishDeviceStatus();
            lastStatusPublish = currentMillis;
        }
    }

    delay(10); 
}


// =========================================================
// === 5. CONNECTION & FAILOVER IMPLEMENTATION ===
// =========================================================

void initEthernet() {
    Serial.println("Initializing Ethernet...");
    
    // === CONFLICT FIX: REMAP SPI PINS ===
    SPI.begin(W5500_SCK, W5500_MISO, W5500_MOSI); 
    Ethernet.init(ETH_CS_PIN); 

    // --- DHCP Configuration ---
    Serial.print("Attempting Ethernet connection via DHCP...");
    int ethStatus = Ethernet.begin(mac);
    
    if (ethStatus == 0) {
        Serial.println("Failed to configure Ethernet (DHCP timeout or link issue).");
        ethConnected = false;
    } else {
        if (Ethernet.hardwareStatus() == EthernetNoHardware) {
            Serial.println("Ethernet shield was not found");
            ethConnected = false;
        } else if (Ethernet.linkStatus() == LinkOFF) {
            Serial.println("Ethernet cable is not connected");
            ethConnected = false;
        } else {
            Serial.print("Ethernet connected with DHCP IP: ");
            Serial.println(Ethernet.localIP());
            ethConnected = true;
            // Set ETHERNET as active only if it was NONE before or if we are actively reconnecting
            if (activeConnection == NONE || activeConnection == WIFI) {
                activeConnection = ETHERNET; 
                switchMQTTClient(); // Force MQTT client switch
            }
        }
    }
}

bool connectToWiFi() {
    if (strlen(config.ssid) == 0) {
        Serial.println("No WiFi SSID configured");
        return false;
    }

    Serial.println("Connecting to WiFi: " + String(config.ssid));
    WiFi.mode(WIFI_STA);
    WiFi.begin(config.ssid, config.password);
    
    wifiConnectStartTime = millis();
    int attempts = 0;
    while (WiFi.status() != WL_CONNECTED && attempts < 20) {
        delay(1000);
        Serial.print(".");
        attempts++;
    }
    
    if (WiFi.status() == WL_CONNECTED) {
        Serial.println("\nWiFi Connected!");
        Serial.print("IP address: ");
        Serial.println(WiFi.localIP());
        wifiConnected = true;
        wifiRSSI = WiFi.RSSI();
        return true;
    } else {
        Serial.println("\nWiFi Connection Failed");
        wifiConnected = false;
        return false;
    }
}

void startAPMode() {
    Serial.println("Starting AP Mode...");
    WiFi.disconnect(true);
    delay(500);
    WiFi.mode(WIFI_AP);
    WiFi.softAP(ap_ssid, ap_password);
    Serial.print("AP IP: ");
    Serial.println(WiFi.softAPIP());
    isAPMode = true;
}

void checkWiFiConnection() {
    if (WiFi.status() == WL_CONNECTED) {
        if (!wifiConnected) {
            Serial.println("\nWiFi connected!");
            Serial.print("IP address: ");
            Serial.println(WiFi.localIP());
        }
        wifiConnected = true;
        wifiRSSI = WiFi.RSSI();
    } else {
        if (wifiConnected) {
            Serial.println("WiFi disconnected.");
        }
        wifiConnected = false;
    }
}

void checkEthernetConnection() {
    // FIX 1: Aggressive re-initialization on link-up
    
    if (Ethernet.linkStatus() == LinkON) {
        if (!ethConnected) {
            Serial.println("Ethernet link came back up. Forcing full re-initialization...");
            // Call initEthernet to handle the full stack setup and DHCP renewal
            initEthernet(); 
        } else {
             // Link is ON and device is tracking connection, maintain DHCP lease
             Ethernet.maintain();
        }
    } else { // LinkOFF
        if (ethConnected) {
            Serial.println("**Ethernet link down!**");
        }
        ethConnected = false;
    }
}

void manageFailover() {
    // Priority: Ethernet (Primary) > WiFi (Secondary)

    if (ethConnected) {
        if (activeConnection != ETHERNET) {
            Serial.println("Switched to Ethernet (Ethernet is now available/reconnected)");
            activeConnection = ETHERNET;
            switchMQTTClient();
        }
    }
    else if (!ethConnected && wifiConnected) {
        if (activeConnection != WIFI) {
            Serial.println("Switched to WiFi (Ethernet unavailable)");
            activeConnection = WIFI;
            switchMQTTClient();
        }
    }
    else if (!ethConnected && !wifiConnected) {
        if (activeConnection != NONE) {
            activeConnection = NONE;
            Serial.println("No active network connection");
        }

        if (millis() % 30000 < 100) {
            // Attempt to re-establish the primary connection
            initEthernet(); 
            
            // Try WiFi reconnection only if we have credentials
            if (strlen(config.ssid) > 0) {
                checkWiFiConnection();
            }
        }
    }
}

void switchMQTTClient() {
    client.disconnect(); 
    
    if (activeConnection == ETHERNET) {
        Serial.println("MQTT: Using Ethernet Client.");
        client.setClient(ethClient);
        activeNetClient = &ethClient; 
    } else if (activeConnection == WIFI) {
        Serial.println("MQTT: Using WiFi Client.");
        client.setClient(wifiClient);
        activeNetClient = &wifiClient; 
    } else {
        activeNetClient = nullptr; 
    }
}


// =========================================================
// === 6. CONFIG MANAGEMENT & MQTT IMPLEMENTATION ===
// =========================================================

void updateTopics() {
    topic_cmnd1 = "cmnd/" + String(config.topic1) + "/Power";
    topic_cmnd2 = "cmnd/" + String(config.topic2) + "/Power";
    topic_cmnd3 = "cmnd/" + String(config.topic3) + "/Power";
    topic_cmnd4 = "cmnd/" + String(config.topic4) + "/Power";
    
    topic_cmnd1_lower = "cmnd/" + String(config.topic1) + "/power";
    topic_cmnd2_lower = "cmnd/" + String(config.topic2) + "/power";
    topic_cmnd3_lower = "cmnd/" + String(config.topic3) + "/power";
    topic_cmnd4_lower = "cmnd/" + String(config.topic4) + "/power";
    
    topic_tele1 = "tele/" + String(config.topic1);
    topic_tele2 = "tele/" + String(config.topic2);
    topic_tele3 = "tele/" + String(config.topic3);
    topic_tele4 = "tele/" + String(config.topic4);
    
    topic_stat1 = "stat/" + String(config.topic1) + "/RESULT";
    topic_stat2 = "stat/" + String(config.topic2) + "/RESULT";
    topic_stat3 = "stat/" + String(config.topic3) + "/RESULT";
    topic_stat4 = "stat/" + String(config.topic4) + "/RESULT";
    
    topic_lwt1 = "tele/" + String(config.topic1) + "/LWT";
    topic_lwt2 = "tele/" + String(config.topic2) + "/LWT";
    topic_lwt3 = "tele/" + String(config.topic3) + "/LWT";
    topic_lwt4 = "tele/" + String(config.topic4) + "/LWT";
}

void loadConfig() {
    EEPROM.begin(EEPROM_SIZE);
    EEPROM.get(0, config);
    EEPROM.end();

    if (!config.configured) {
        // Default WiFi credentials
        strcpy(config.ssid, default_wifi_ssid);
        strcpy(config.password, default_wifi_password);
        
        // HARDCODED MQTT DETAILS (from your screenshot)
        strcpy(config.mqtt_server, "mgd.sworks.co.in");  // Changed from mqtt.sworks.co.in
        strcpy(config.mqtt_user, "sworks");
        strcpy(config.mqtt_pass, "S@works@1231");
        config.mqtt_port = 1883;
        
        // Default topics (can be changed by user)
        strcpy(config.topic1, "diversndrafttest");  // From your screenshot
        strcpy(config.topic2, "Device2");
        strcpy(config.topic3, "Device3");
        strcpy(config.topic4, "Device4");
        
        config.configured = true;  // Mark as configured since MQTT is hardcoded
    }
    
    updateTopics();
}

void saveConfig() {
    config.configured = true;
    EEPROM.begin(EEPROM_SIZE);
    EEPROM.put(0, config);
    EEPROM.commit();
    EEPROM.end();
    updateTopics();
}

void publishRelayChangeStatus(int relay, bool state) {
    if (!client.connected()) return;

    String powerState = state ? "ON" : "OFF";
    String resultTopic, powerTopic;
    String deviceTopic;
    
    switch(relay) {
        case RELAY1: resultTopic = topic_stat1; deviceTopic = String(config.topic1); break;
        case RELAY2: resultTopic = topic_stat2; deviceTopic = String(config.topic2); break;
        case RELAY3: resultTopic = topic_stat3; deviceTopic = String(config.topic3); break;
        case RELAY4: resultTopic = topic_stat4; deviceTopic = String(config.topic4); break;
        default: return;
    }
    powerTopic = "stat/" + deviceTopic + "/POWER";
    
    if (client.publish(powerTopic.c_str(), powerState.c_str())) {
        Serial.println("Published: " + powerTopic + " = " + powerState);
    }
    
    String resultJson = "{\"POWER\":\"" + powerState + "\"}";
    if (client.publish(resultTopic.c_str(), resultJson.c_str())) {
        Serial.println("Published: " + resultTopic + " = " + resultJson);
    }
}

void setRelay(int relay, bool state) {
    digitalWrite(relay, state);
    
    if (activeConnection != NONE && client.connected()) {
        publishRelayChangeStatus(relay, state);
    }
}

void publishDeviceStatus() {
    if (!client.connected()) return;

    unsigned long currentTime = millis();
    unsigned long uptimeSec = currentTime / 1000;
    
    char uptimeStr[20];
    sprintf(uptimeStr, "%dT%02lu:%02lu:%02lu", uptimeSec / 86400, (uptimeSec % 86400) / 3600, (uptimeSec % 3600) / 60, uptimeSec % 60);
    
    char timeStr[25];
    unsigned long secondsToday = (uptimeSec % 86400);
    sprintf(timeStr, "2025-01-01T%02lu:%02lu:%02lu", secondsToday / 3600, (secondsToday % 3600) / 60, secondsToday % 60);
    
    int heap = ESP.getFreeHeap() / 1024; 
    
    IPAddress currentIP;
    String currentMAC;
    if (activeConnection == ETHERNET) {
        currentIP = Ethernet.localIP();
        char mac_str[18];
        sprintf(mac_str, "%02X:%02X:%02X:%02X:%02X:%02X", mac[0], mac[1], mac[2], mac[3], mac[4], mac[5]);
        currentMAC = mac_str;
    } else if (activeConnection == WIFI) {
        currentIP = WiFi.localIP();
        currentMAC = WiFi.macAddress();
    } else {
        currentIP.fromString("0.0.0.0");
        currentMAC = "N/A";
    }

    int relayPins[] = {RELAY1, RELAY2, RELAY3, RELAY4};
    String statTopics[] = {topic_stat1, topic_stat2, topic_stat3, topic_stat4};
    String powerTopics[] = {"stat/" + String(config.topic1) + "/POWER",
                            "stat/" + String(config.topic2) + "/POWER",
                            "stat/" + String(config.topic3) + "/POWER",
                            "stat/" + String(config.topic4) + "/POWER"};
    String deviceNames[] = {config.topic1, config.topic2, config.topic3, config.topic4};
    
    for(int i = 0; i < 4; i++) {
        String topic_tele;
        String deviceName = deviceNames[i];
        bool relayState = digitalRead(relayPins[i]);
        String powerState = relayState ? "ON" : "OFF";
        
        switch(i) {
            case 0: topic_tele = topic_tele1; break;
            case 1: topic_tele = topic_tele2; break;
            case 2: topic_tele = topic_tele3; break;
            case 3: topic_tele = topic_tele4; break;
        }
        
        // Publish POWER topic (stat/{topic}/POWER)
        if (client.publish(powerTopics[i].c_str(), powerState.c_str())) {
            Serial.println("Published POWER for " + deviceName + " to: " + powerTopics[i] + " = " + powerState);
        }
        
        // Publish RESULT topic (stat/{topic}/RESULT)
        String resultJson = "{\"POWER\":\"" + powerState + "\"}";
        if (client.publish(statTopics[i].c_str(), resultJson.c_str())) {
            Serial.println("Published RESULT for " + deviceName + " to: " + statTopics[i] + " = " + resultJson);
        }
        
        // Publish STATE topic (tele/{topic}/STATE)
        StaticJsonDocument<2048> doc;
        
        doc["Time"] = timeStr;
        doc["Uptime"] = uptimeStr;
        doc["UptimeSec"] = uptimeSec;
        doc["Heap"] = heap;
        doc["SleepMode"] = "Dynamic";
        doc["Sleep"] = 50;
        doc["LoadAvg"] = 19;
        doc["MqttCount"] = 1;
        doc["POWER"] = powerState;
        
        JsonObject wifi = doc.createNestedObject("Wifi");
        wifi["AP"] = 1;
        wifi["SSId"] = String(config.ssid); 
        wifi["BSSId"] = WiFi.BSSIDstr();
        wifi["Channel"] = WiFi.channel();
        wifi["Mode"] = "11n";
        wifi["RSSI"] = WiFi.RSSI();
        wifi["Signal"] = WiFi.RSSI() + 100;
        wifi["LinkCount"] = 1;
        wifi["Downtime"] = "0T00:00:06";
        
        doc["Hostname"] = "esp32-" + String(ESP.getEfuseMac(), HEX);
        doc["IPAddress"] = currentIP.toString();
        doc["Connection"] = (activeConnection == ETHERNET ? "Ethernet" : activeConnection == WIFI ? "WiFi" : "None");
        doc["MAC"] = currentMAC;
        
        String jsonString;
        if (serializeJson(doc, jsonString) > 0) {
            if (client.publish((topic_tele + "/STATE").c_str(), jsonString.c_str())) {
                Serial.println("Published STATE for " + deviceName + " to: " + topic_tele + "/STATE");
            } else {
                Serial.println("FAILED to publish STATE for " + deviceName);
            }
        } else {
            Serial.println("ERROR: Failed to serialize JSON for " + deviceName);
        }
    }
}

void callback(char* topic, byte* message, unsigned int length) {
    String payload = "";
    for (unsigned int i = 0; i < length; i++) {
        payload += (char)message[i];
    }

    Serial.print("MQTT: ");
    Serial.print(topic);
    Serial.print(" -> ");
    Serial.println(payload);

    bool state = (payload == "ON" || payload == "on" || payload == "1" || payload == "2");

    String topicStr = String(topic);
    
    if (topicStr == topic_cmnd1 || topicStr == topic_cmnd1_lower) {
        setRelay(RELAY1, state);
    }
    else if (topicStr == topic_cmnd2 || topicStr == topic_cmnd2_lower) {
        setRelay(RELAY2, state);
    }
    else if (topicStr == topic_cmnd3 || topicStr == topic_cmnd3_lower) {
        setRelay(RELAY3, state);
    }
    else if (topicStr == topic_cmnd4 || topicStr == topic_cmnd4_lower) {
        setRelay(RELAY4, state);
    }
}

void reconnect() {
    if (activeConnection == NONE) return;

    Serial.print("Connecting to MQTT...");
    String clientId = "ESP32Client-" + String(ESP.getEfuseMac(), HEX);
    
    String lwtMessage = "Offline";
    
    if (client.connect(clientId.c_str(), config.mqtt_user, config.mqtt_pass, 
                        topic_lwt1.c_str(), 0, true, lwtMessage.c_str())) {
        Serial.println("connected");
        
        client.publish(topic_lwt1.c_str(), "Online", true);
        client.publish(topic_lwt2.c_str(), "Online", true);
        client.publish(topic_lwt3.c_str(), "Online", true);
        client.publish(topic_lwt4.c_str(), "Online", true);

        client.subscribe(topic_cmnd1.c_str());
        client.subscribe(topic_cmnd2.c_str());
        client.subscribe(topic_cmnd3.c_str());
        client.subscribe(topic_cmnd4.c_str());
        
        client.subscribe(topic_cmnd1_lower.c_str());
        client.subscribe(topic_cmnd2_lower.c_str());
        client.subscribe(topic_cmnd3_lower.c_str());
        client.subscribe(topic_cmnd4_lower.c_str());

        publishDeviceStatus();
        
    } else {
        Serial.print("failed, rc=");
        Serial.print(client.state());
        Serial.print(" on client ");
        Serial.print(activeConnection == ETHERNET ? "ETH" : "WIFI");
        Serial.println(" retry in 5 sec...");
    }
}


// =========================================================
// === 7. WEB SERVER IMPLEMENTATION ===
// =========================================================

void setupWebUI() {
    server.on("/", handleRoot);
    server.on("/wifi", handleWifiConfig);  // WiFi configuration page
    server.on("/topic", handleTopicConfig); // Topic configuration page
    server.on("/restart", [](){ 
        server.send(200, "text/html; charset=utf-8", "<!DOCTYPE html><html><body style='font-family:Arial;text-align:center;padding:50px;'><h2>🔄 Restarting Device...</h2><p>Device will restart in 3 seconds.</p></body></html>");
        delay(3000);
        ESP.restart();
    });
    
    server.on("/relay1/on", [](){ handleRelayRoute(RELAY1, true); });
    server.on("/relay1/off", [](){ handleRelayRoute(RELAY1, false); });
    server.on("/relay2/on", [](){ handleRelayRoute(RELAY2, true); });
    server.on("/relay2/off", [](){ handleRelayRoute(RELAY2, false); });
    server.on("/relay3/on", [](){ handleRelayRoute(RELAY3, true); });
    server.on("/relay3/off", [](){ handleRelayRoute(RELAY3, false); });
    server.on("/relay4/on", [](){ handleRelayRoute(RELAY4, true); });
    server.on("/relay4/off", [](){ handleRelayRoute(RELAY4, false); });

    server.on("/all/on", [](){ 
        handleAllRelays(HIGH);
    });
    server.on("/all/off", [](){ 
        handleAllRelays(LOW);
    });

    server.onNotFound(handleNotFound);

    server.begin();
    Serial.println("Web server started");
}

void handleRelayRoute(int relay, bool state) {
    setRelay(relay, state);
    server.sendHeader("Location", "/");
    server.send(303);
}

void handleRelayControl(int relay, bool state) {
    setRelay(relay, state);
    server.sendHeader("Location", "/");
    server.send(302, "text/plain", "Relay state updated");
}

void handleAllRelays(bool state) {
    setRelay(RELAY1, state);
    setRelay(RELAY2, state);
    setRelay(RELAY3, state);
    setRelay(RELAY4, state);
    server.sendHeader("Location", "/");
    server.send(303);
}

void handleRestart() {
    server.send(200, "text/plain", "Restarting...");
    delay(100);
    ESP.restart();
}

void handleNotFound() {
    String message = "File Not Found\n\n";
    message += "URI: ";
    message += server.uri();
    message += "\nMethod: ";
    message += (server.method() == HTTP_GET) ? "GET" : "POST";
    server.send(404, "text/plain", message);
}

void handleRoot() {
    String html = "<!DOCTYPE html><html><head><title>ESP32 Controller</title>";
    html += "<meta charset='UTF-8'>";
    html += "<meta name='viewport' content='width=device-width, initial-scale=1'>";
    html += "<style>";
    html += "* { box-sizing: border-box; }";
    html += "body { font-family: Arial, sans-serif; text-align: center; background: #f5f5f5; margin: 0; padding: 20px; }";
    html += ".container { max-width: 900px; margin: 0 auto; }";
    html += ".card { background: white; padding: 20px; border-radius: 10px; box-shadow: 0 2px 10px rgba(0,0,0,0.1); margin: 20px 0; }";
    html += "input, select { margin: 10px; padding: 12px; width: calc(100% - 20px); border: 1px solid #ccc; border-radius: 5px; font-size: 16px; }";
    html += "button { background: #2196F3; color: white; padding: 12px 20px; border: none; border-radius: 5px; cursor: pointer; margin: 5px; font-size: 14px; }";
    html += ".wifi-btn { background: #9C27B0; }";
    html += ".topic-btn { background: #FF9800; }";
    html += ".info { background: #e3f2fd; padding: 15px; border-radius: 5px; margin: 15px 0; }";
    html += ".relay-box { margin: 10px; padding: 15px; border: 1px solid #ccc; border-radius: 10px; display: inline-block; width: 180px; background: white; vertical-align: top; min-height: 180px; }";
    html += ".relay-box h3 { margin: 5px 0 10px 0; font-size: 18px; }";
    html += ".relay-box .status { font-size: 16px; font-weight: bold; margin: 10px 0; }";
    html += ".relay-box .topic { font-size: 12px; color: #666; margin: 5px 0 15px 0; }";
    html += ".relay-box .btn-group { display: flex; justify-content: center; gap: 5px; }";
    html += ".relay-box .btn-group button { flex: 1; padding: 8px 5px; font-size: 12px; }";
    html += ".wifi-info { background: #fff3cd; padding: 15px; border-radius: 5px; margin: 15px 0; text-align: left; }";
    html += ".topic-config { background: #e8f5e8; padding: 15px; border-radius: 5px; margin: 15px 0; text-align: left; }";
    html += ".mqtt-info { background: #e1f5fe; padding: 15px; border-radius: 5px; margin: 15px 0; text-align: left; }";
    html += "h1 { color: #333; margin-bottom: 20px; }";
    html += "h2 { color: #444; margin-top: 0; }";
    html += "h3 { color: #555; }";
    html += ".status-on { color: #4CAF50; }";
    html += ".status-off { color: #f44336; }";
    html += ".icon { font-size: 24px; margin-right: 8px; }";
    html += ".fixed-details { background: #f8f8f8; padding: 10px; border-radius: 5px; margin: 5px 0; }";
    html += "</style>";
    html += "</head><body>";
    html += "<div class='container'>";
    html += "<h1>🚀 ESP32 Dual Connectivity & MQTT Relay</h1>";
    
    // --- Network Information Card ---
    html += "<div class='wifi-info'>";
    html += "<h2>📡 Network Information</h2>";
    if (isAPMode) {
        html += "<p><strong>Mode:</strong> 🔵 Configuration Mode</p>";
        html += "<p><strong>Hotspot:</strong> " + String(ap_ssid) + "</p>";
        html += "<p><strong>Access IP:</strong> 192.168.4.1</p>";
    } else {
        String connStatus = "❌ No Connection";
        String connIP = "0.0.0.0";
        String connType = "None";
        String mqttStatus = client.connected() ? "🟢 Connected" : "🔴 Disconnected";

        if (activeConnection == ETHERNET) {
            connStatus = "🟢 Ethernet Connected (DHCP)";
            connIP = Ethernet.localIP().toString();
            connType = "Ethernet (SCK:" + String(W5500_SCK) + ", MISO:" + String(W5500_MISO) + ", CS:" + String(ETH_CS_PIN) + ")";
        } else if (activeConnection == WIFI) {
            connStatus = "🟡 WiFi Connected (SSID: " + String(config.ssid) + ")";
            connIP = WiFi.localIP().toString();
            connType = "WiFi";
        }
        
        html += String("<h3>Active Connection: ") + connStatus + "</h3>";
        html += "<p><strong>Active Interface:</strong> " + connType + (autoFailoverEnabled ? " (Auto Failover)" : " (Manual)") + "</p>";
        html += "<p><strong>IP Address:</strong> " + connIP + "</p>";
        if (activeConnection == WIFI) html += "<p><strong>WiFi RSSI:</strong> " + String(WiFi.RSSI()) + " dBm</p>";
        html += "<p><strong>MQTT Status:</strong> " + mqttStatus + "</p>";
        
        // Connection Status
        html += "<p><strong>Ethernet:</strong> " + String(ethConnected ? "🟢 Connected" : "🔴 Disconnected") + "</p>";
        html += "<p><strong>WiFi:</strong> " + String(wifiConnected ? "🟢 Connected" : "🔴 Disconnected") + "</p>";
    }
    html += "</div>";

    // --- MQTT Information Card (Fixed Details) ---
    html += "<div class='mqtt-info'>";
    html += "<h2>📡 MQTT Configuration (Fixed)</h2>";
    html += "<div class='fixed-details'>";
    html += "<p><strong>Server:</strong> " + String(config.mqtt_server) + ":" + String(config.mqtt_port) + "</p>";
    html += "<p><strong>Username:</strong> " + String(config.mqtt_user) + "</p>";
    html += "<p><strong>Password:</strong> ********</p>";
    html += "</div>";
    html += "<p><em>Note: MQTT server credentials are fixed and cannot be changed.</em></p>";
    html += "</div>";

    // --- Topic Configuration Display ---
    html += "<div class='topic-config'>";
    html += "<h2>📡 MQTT Topic Structure</h2>";
    html += "<p><strong>Device-1 Topic:</strong> " + String(config.topic1) + " (Relay Pin " + String(RELAY1) + ")</p>";
    html += "<p><strong>Device-2 Topic:</strong> " + String(config.topic2) + " (Relay Pin " + String(RELAY2) + ")</p>";
    html += "<p><strong>Device-3 Topic:</strong> " + String(config.topic3) + " (Relay Pin " + String(RELAY3) + ")</p>";
    html += "<p><strong>Device-4 Topic:</strong> " + String(config.topic4) + " (Relay Pin " + String(RELAY4) + ")</p>";
    html += "<hr>";
    html += "<p><strong>Commands:</strong> cmnd/{topic}/Power or cmnd/{topic}/power</p>";
    html += "<p><strong>Status Updates:</strong> STATE, POWER, RESULT updated every 10 seconds</p>";
    html += "</div>";

    if (isAPMode) {
        html += "<div class='info'>";
        html += "<h2>⚙️ WiFi Configuration Required</h2>";
        html += "<p>Please configure WiFi settings to start operation.</p>";
        html += "<p><strong>Note:</strong> MQTT server is pre-configured and cannot be changed.</p>";
        html += "</div>";
        
        html += "<div class='card'>";
        html += "<h2>Device Configuration</h2>";
        html += "<a href='/wifi'><button class='wifi-btn'>Configure WiFi</button></a><br><br>";
        html += "<a href='/topic'><button class='topic-btn'>Configure MQTT Topics</button></a><br>";
        html += "</div>";
    } else {
        // Operational mode - Relay Control
        html += "<div class='card'>";
        html += "<h2>🔌 Relay Control</h2>";
        
        auto addRelayBox = [&](int num, int pin, String topic) {
           html += "<div class='relay-box'>";
           html += "<h3>Relay " + String(num) + "</h3>";
           
           bool isOn = digitalRead(pin);
           html += "<div class='status " + String(isOn ? "status-on" : "status-off") + "'>";
           html += (isOn ? "🟢 ON" : "🔴 OFF");
           html += "</div>";
           
           html += "<div class='topic'>" + topic + "</div>";
           
           html += "<div class='btn-group'>";
           html += "<a href='/relay" + String(num) + "/on'>";
           html += "<button style='background:#4CAF50;'>ON</button>";
           html += "</a>";
           html += "<a href='/relay" + String(num) + "/off'>";
           html += "<button style='background:#f44336;'>OFF</button>";
           html += "</a>";
           html += "</div>";
           html += "</div>";
        };

        addRelayBox(1, RELAY1, String(config.topic1));
        addRelayBox(2, RELAY2, String(config.topic2));
        addRelayBox(3, RELAY3, String(config.topic3));
        addRelayBox(4, RELAY4, String(config.topic4));

        html += "<div style='clear:both; margin-top:20px;'>";
        html += "<a href='/all/on'><button style='margin:5px;'>ALL ON</button></a>";
        html += "<a href='/all/off'><button style='margin:5px;'>ALL OFF</button></a>";
        html += "</div>";
        html += "</div>";

        // Status information
        html += "<div class='card'>";
        html += "<h2>📊 System Status</h2>";
        html += "<p><strong>Last Update:</strong> " + String((millis() - lastStatusPublish) / 1000) + " seconds ago</p>";
        html += "<p><strong>Next Update:</strong> " + String((STATUS_INTERVAL - (millis() - lastStatusPublish)) / 1000) + " seconds</p>";
        html += "<p><strong>Status Topics Updated:</strong> STATE, POWER, RESULT (every 10s)</p>";
        html += "</div>";

        html += "<div class='card'>";
        html += "<h2>🔧 Configuration Options</h2>";
        html += "<a href='/wifi'><button class='wifi-btn'>Change WiFi Settings</button></a><br><br>";
        html += "<a href='/topic'><button class='topic-btn'>Change MQTT Topics</button></a><br>";
        html += "<p><em>Note: MQTT server credentials are fixed and cannot be changed.</em></p>";
        html += "</div>";
    }

    html += "<div class='card'>";
    html += "<a href='/restart'><button style='background:#795548;'>🔄 Restart Device</button></a>";
    html += "</div>";

    html += "</div></body></html>";
    server.send(200, "text/html; charset=utf-8", html);
}

void handleWifiConfig() {
    if (server.method() == HTTP_POST) {
        String new_ssid = server.arg("ssid");
        String new_password = server.arg("password");
        
        // Save WiFi configuration only
        new_ssid.toCharArray(config.ssid, sizeof(config.ssid));
        new_password.toCharArray(config.password, sizeof(config.password));
        
        saveConfig();
        
        String html = "<!DOCTYPE html><html><head><meta charset='UTF-8'><meta http-equiv='refresh' content='15;url=/'><style>body{font-family:Arial;text-align:center;padding:50px;}</style></head>";
        html += "<body><h2>✅ WiFi Configuration Saved!</h2>";
        html += "<p>Device is now attempting to connect to WiFi...</p>";
        html += "<p>This page will refresh in 15 seconds.</p>";
        html += "</body></html>";
        server.send(200, "text/html; charset=utf-8", html);
        
        delay(500);
        if (connectToWiFi()) {
            isAPMode = false;
            WiFi.softAPdisconnect(true);
        } else {
            isAPMode = true;
        }
        return;
    }

    int n = WiFi.scanNetworks();
    String html = "<!DOCTYPE html><html><head><meta charset='UTF-8'><title>WiFi Config</title>";
    html += "<meta name='viewport' content='width=device-width, initial-scale=1'>";
    html += "<style>body{font-family:Arial;text-align:center;padding:20px;}";
    html += "input,select{margin:10px;padding:12px;width:90%;max-width:400px;border:1px solid #ccc;border-radius:5px;font-size:16px;}";
    html += "button{background:#9C27B0;color:white;padding:15px 30px;border:none;border-radius:5px;cursor:pointer;margin:10px;font-size:16px;}";
    html += ".card{background:white;padding:25px;border-radius:10px;box-shadow:2px 2px 10px #ccc;margin:20px auto;max-width:500px;}";
    html += ".network{background:#f5f5f5;padding:12px;margin:8px;border-radius:5px;cursor:pointer;text-align:left;}";
    html += ".network:hover{background:#e0e0e0;}";
    html += ".section{margin:20px 0;padding:15px;background:#f8f8f8;border-radius:5px;}";
    html += ".fixed-info{background:#e1f5fe;padding:15px;border-radius:5px;margin:15px 0;}";
    html += "label{display:block;margin:10px 0 5px 0;font-weight:bold;text-align:left;}";
    html += "</style>";
    html += "<script>";
    html += "function selectNetwork(ssid){";
    html += "document.getElementById('ssid').value=ssid;";
    html += "document.getElementById('ssid').focus();";
    html += "}";
    html += "</script>";
    html += "</head>";
    html += "<body><h1>WiFi Configuration</h1>";
    html += "<div class='card'>";
    
    // Show fixed MQTT info
    html += "<div class='fixed-info'>";
    html += "<h3>Fixed MQTT Server Details:</h3>";
    html += "<p><strong>Server:</strong> " + String(config.mqtt_server) + ":" + String(config.mqtt_port) + "</p>";
    html += "<p><strong>Username:</strong> " + String(config.mqtt_user) + "</p>";
    html += "<p><strong>Password:</strong> ********</p>";
    html += "<p><em>Note: MQTT server details cannot be changed</em></p>";
    html += "</div>";
    
    html += "<form method='POST'>";
    
    html += "<div class='section'>";
    html += "<h3>WiFi Settings</h3>";
    html += "<label for='ssid'>WiFi SSID:</label>";
    html += "<input type='text' id='ssid' name='ssid' placeholder='Enter WiFi SSID' value='" + String(config.ssid) + "' required>";
    html += "<label for='password'>WiFi Password:</label>";
    html += "<input type='password' name='password' placeholder='Enter WiFi Password' value='" + String(config.password) + "'>";
    html += "</div>";
    
    html += "<button type='submit'>Save WiFi Configuration</button>";
    html += "</form>";
    
    if (n > 0) {
        html += "<h3>Available WiFi Networks:</h3>";
        for (int i = 0; i < n; ++i) {
            html += "<div class='network' onclick='selectNetwork(\"" + WiFi.SSID(i) + "\")'>";
            html += "<strong>" + WiFi.SSID(i) + "</strong> (" + String(WiFi.RSSI(i)) + "dB)";
            html += (WiFi.encryptionType(i) == WIFI_AUTH_OPEN) ? " <span style='color:green;'>[Open]</span>" : " <span style='color:red;'>[Secured]</span>";
            html += "</div>";
        }
    } else {
        html += "<p>No WiFi networks found. Please manually enter SSID.</p>";
    }
    
    html += "<br><a href='/'><button style='background:#757575;'>Back to Main</button></a>";
    html += "</div></body></html>";
    server.send(200, "text/html; charset=utf-8", html);
}

void handleTopicConfig() {
    if (server.method() == HTTP_POST) {
        server.arg("topic1").toCharArray(config.topic1, sizeof(config.topic1));
        server.arg("topic2").toCharArray(config.topic2, sizeof(config.topic2));
        server.arg("topic3").toCharArray(config.topic3, sizeof(config.topic3));
        server.arg("topic4").toCharArray(config.topic4, sizeof(config.topic4));
        saveConfig();
        server.sendHeader("Location", "/");
        server.send(303);
        return;
    }

    String html = "<!DOCTYPE html><html><head><meta charset='UTF-8'><title>Topic Config</title>";
    html += "<meta name='viewport' content='width=device-width, initial-scale=1'>";
    html += "<style>body{font-family:Arial;text-align:center;padding:20px;}";
    html += "input{margin:10px;padding:12px;width:90%;max-width:400px;border:1px solid #ccc;border-radius:5px;font-size:16px;}";
    html += "button{background:#FF9800;color:white;padding:15px 30px;border:none;border-radius:5px;cursor:pointer;margin:10px;font-size:16px;}";
    html += ".card{background:white;padding:25px;border-radius:10px;box-shadow:2px 2px 10px #ccc;margin:20px auto;max-width:500px;}";
    html += ".topic-section{margin:15px 0;padding:15px;background:#f8f8f8;border-radius:5px;}";
    html += ".fixed-info{background:#e1f5fe;padding:15px;border-radius:5px;margin:15px 0;}";
    html += "label{display:block;margin:10px 0 5px 0;font-weight:bold;text-align:left;}";
    html += "</style></head>";
    html += "<body><h1>MQTT Topic Configuration</h1>";
    html += "<div class='card'>";
    
    // Show fixed MQTT info
    html += "<div class='fixed-info'>";
    html += "<h3>Fixed MQTT Server Details:</h3>";
    html += "<p><strong>Server:</strong> " + String(config.mqtt_server) + ":" + String(config.mqtt_port) + "</p>";
    html += "<p><strong>Username:</strong> " + String(config.mqtt_user) + "</p>";
    html += "<p><strong>Password:</strong> ********</p>";
    html += "<p><em>Note: MQTT server details cannot be changed</em></p>";
    html += "</div>";
    
    html += "<p>Configure individual topics for each relay device:</p>";
    html += "<form method='POST'>";
    
    html += "<div class='topic-section'>";
    html += "<label for='topic1'>Device-1 Topic:</label>";
    html += "<input type='text' name='topic1' placeholder='e.g., diversndrafttest' value='" + String(config.topic1) + "' required>";
    html += "</div>";
    
    html += "<div class='topic-section'>";
    html += "<label for='topic2'>Device-2 Topic:</label>";
    html += "<input type='text' name='topic2' placeholder='e.g., Device2' value='" + String(config.topic2) + "' required>";
    html += "</div>";
    
    html += "<div class='topic-section'>";
    html += "<label for='topic3'>Device-3 Topic:</label>";
    html += "<input type='text' name='topic3' placeholder='e.g., Device3' value='" + String(config.topic3) + "' required>";
    html += "</div>";
    
    html += "<div class='topic-section'>";
    html += "<label for='topic4'>Device-4 Topic:</label>";
    html += "<input type='text' name='topic4' placeholder='e.g., Device4' value='" + String(config.topic4) + "' required>";
    html += "</div>";
    
    html += "<button type='submit'>Save All Topics</button>";
    html += "</form>";
    html += "<br><a href='/'><button style='background:#757575;'>Back to Main</button></a>";
    html += "</div></body></html>";
    server.send(200, "text/html; charset=utf-8", html);
}
