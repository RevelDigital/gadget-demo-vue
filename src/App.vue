<script setup>
import { ref, onMounted } from "vue";
import { createPlayerClient } from "@reveldigital/client-sdk";
import HelloWorld from "./components/HelloWorld.vue";

// Reactive data for SDK values
const sdkData = ref({
  device: {},
  location: {},
  content: {},
  system: {},
  display: {},
  errors: [],
});

// Reactive data for actions
const actionResults = ref([]);
const actionInputs = ref({
  command: { name: "reload", arg: "" },
  remoteCommand: { deviceKeys: "", name: "reload", arg: "" },
  track: { eventName: "test_event", properties: '{"key": "value"}' },
  timeEvent: { eventName: "timed_test" },
  newSession: { id: "" },
  callback: { args: "test, data" },
});

const isLoading = ref(true);
let clientInstance = null;

// Initialize SDK and fetch all available data
onMounted(async () => {
  try {
    // Initialize the Revel Digital Client SDK
    const client = createPlayerClient();
    clientInstance = client;

    // Get device information
    const device = await client.getDevice().catch((e) => null);
    sdkData.value.device = {
      deviceDetails: device
        ? JSON.stringify(device, null, 2)
        : "Error: Could not retrieve device details",
      deviceKey: await client
        .getDeviceKey()
        .catch((e) => `Error: ${e.message}`),
      sdkVersion: await client
        .getSdkVersion()
        .catch((e) => `Error: ${e.message}`),
      isPreviewMode: await client
        .isPreviewMode()
        .catch((e) => `Error: ${e.message}`),
    };

    // Get time and timezone information
    sdkData.value.location = {
      deviceTime: await client
        .getDeviceTime()
        .catch((e) => `Error: ${e.message}`),
      timezoneName: await client
        .getDeviceTimeZoneName()
        .catch((e) => `Error: ${e.message}`),
      timezoneId: await client
        .getDeviceTimeZoneID()
        .catch((e) => `Error: ${e.message}`),
      timezoneOffset: await client
        .getDeviceTimeZoneOffset()
        .catch((e) => `Error: ${e.message}`),
      languageCode: await client
        .getLanguageCode()
        .catch((e) => `Error: ${e.message}`),
    };

    // Get visualization dimensions
    sdkData.value.display = {
      width: await client.getWidth().catch((e) => `Error: ${e.message}`),
      height: await client.getHeight().catch((e) => `Error: ${e.message}`),
      duration: await client.getDuration().catch((e) => `Error: ${e.message}`),
    };

    // Get system information
    sdkData.value.system = {
      revelRoot: await client
        .getRevelRoot()
        .catch((e) => `Error: ${e.message}`),
      commandMap: await client
        .getCommandMap()
        .catch((e) => `Error: ${e.message}`),
    };

    // Get preferences (if available)
    try {
      const prefs = client.getPrefs();
      sdkData.value.content = {
        prefsAvailable: prefs ? "Yes" : "No",
        prefsType: prefs ? typeof prefs : "N/A",
      };
    } catch (e) {
      sdkData.value.content = {
        prefsAvailable: `Error: ${e.message}`,
        prefsType: "N/A",
      };
    }
  } catch (error) {
    sdkData.value.errors.push(`SDK Initialization Error: ${error.message}`);
    console.error("Error initializing Revel Digital SDK:", error);
  } finally {
    isLoading.value = false;
  }
});

// Helper function to format values for display
const formatValue = (value) => {
  if (value === null || value === undefined) return "N/A";
  if (typeof value === "object") return JSON.stringify(value, null, 2);
  return String(value);
};

// Action functions
const addActionResult = (action, result, status = "success") => {
  actionResults.value.unshift({
    timestamp: new Date().toLocaleTimeString(),
    action,
    result,
    status,
  });
  // Keep only last 10 results
  if (actionResults.value.length > 10) {
    actionResults.value.pop();
  }
};

const executeCommand = () => {
  try {
    if (!clientInstance) throw new Error("Client not initialized");
    clientInstance.sendCommand(
      actionInputs.value.command.name,
      actionInputs.value.command.arg
    );
    addActionResult(
      "Send Command",
      `Command "${actionInputs.value.command.name}" sent with arg: "${actionInputs.value.command.arg}"`
    );
  } catch (error) {
    addActionResult("Send Command", error.message, "error");
  }
};

const executeRemoteCommand = () => {
  try {
    if (!clientInstance) throw new Error("Client not initialized");
    const deviceKeys = actionInputs.value.remoteCommand.deviceKeys
      .split(",")
      .map((k) => k.trim())
      .filter((k) => k);
    if (deviceKeys.length === 0)
      throw new Error("At least one device key is required");
    clientInstance.sendRemoteCommand(
      deviceKeys,
      actionInputs.value.remoteCommand.name,
      actionInputs.value.remoteCommand.arg
    );
    addActionResult(
      "Send Remote Command",
      `Remote command "${actionInputs.value.remoteCommand.name}" sent to ${deviceKeys.length} device(s)`
    );
  } catch (error) {
    addActionResult("Send Remote Command", error.message, "error");
  }
};

const executeTrack = () => {
  try {
    if (!clientInstance) throw new Error("Client not initialized");
    let properties = undefined;
    if (actionInputs.value.track.properties.trim()) {
      properties = JSON.parse(actionInputs.value.track.properties);
    }
    clientInstance.track(actionInputs.value.track.eventName, properties);
    addActionResult(
      "Track Event",
      `Event "${
        actionInputs.value.track.eventName
      }" tracked with properties: ${JSON.stringify(properties)}`
    );
  } catch (error) {
    addActionResult("Track Event", error.message, "error");
  }
};

const executeTimeEvent = () => {
  try {
    if (!clientInstance) throw new Error("Client not initialized");
    clientInstance.timeEvent(actionInputs.value.timeEvent.eventName);
    addActionResult(
      "Time Event",
      `Timed event "${actionInputs.value.timeEvent.eventName}" started`
    );
  } catch (error) {
    addActionResult("Time Event", error.message, "error");
  }
};

const executeNewSession = () => {
  try {
    if (!clientInstance) throw new Error("Client not initialized");
    const sessionId = actionInputs.value.newSession.id.trim() || undefined;
    clientInstance.newEventSession(sessionId);
    addActionResult(
      "New Session",
      sessionId
        ? `New session started with ID: ${sessionId}`
        : "New session started with auto-generated ID"
    );
  } catch (error) {
    addActionResult("New Session", error.message, "error");
  }
};

const executeCallback = () => {
  try {
    if (!clientInstance) throw new Error("Client not initialized");
    const args = actionInputs.value.callback.args
      .split(",")
      .map((arg) => arg.trim());
    clientInstance.callback(...args);
    addActionResult(
      "Callback",
      `Callback executed with args: [${args.join(", ")}]`
    );
  } catch (error) {
    addActionResult("Callback", error.message, "error");
  }
};

const executeFinish = () => {
  try {
    if (!clientInstance) throw new Error("Client not initialized");
    clientInstance.finish();
    addActionResult("Finish", "Finish signal sent to player");
  } catch (error) {
    addActionResult("Finish", error.message, "error");
  }
};

const clearActionResults = () => {
  actionResults.value = [];
};
</script>

<template>
  <header>
    <div class="wrapper">
      <HelloWorld msg="Revel Digital SDK Demo!" />
    </div>
  </header>

  <main>
    <div class="main-layout">
      <!-- SDK Data Section -->
      <div class="sdk-container">
        <div v-if="isLoading" class="loading">Loading SDK data...</div>

        <div v-else class="sdk-data">
          <!-- Error Messages -->
          <div v-if="sdkData.errors.length > 0" class="error-section">
            <h3>Errors</h3>
            <div class="error-list">
              <div
                v-for="error in sdkData.errors"
                :key="error"
                class="error-item"
              >
                {{ error }}
              </div>
            </div>
          </div>

          <!-- Device Information -->
          <div class="data-section">
            <h3>Device Information</h3>
            <div class="data-grid">
              <div class="data-item">
                <label>Device Details:</label>
                <span class="long-text">{{
                  formatValue(sdkData.device.deviceDetails)
                }}</span>
              </div>
              <div class="data-item">
                <label>Device Key:</label>
                <span>{{ formatValue(sdkData.device.deviceKey) }}</span>
              </div>
              <div class="data-item">
                <label>SDK Version:</label>
                <span>{{ formatValue(sdkData.device.sdkVersion) }}</span>
              </div>
              <div class="data-item">
                <label>Preview Mode:</label>
                <span>{{ formatValue(sdkData.device.isPreviewMode) }}</span>
              </div>
            </div>
          </div>

          <!-- Time and Timezone Information -->
          <div class="data-section">
            <h3>Time and Timezone Information</h3>
            <div class="data-grid">
              <div class="data-item">
                <label>Device Time:</label>
                <span>{{ formatValue(sdkData.location.deviceTime) }}</span>
              </div>
              <div class="data-item">
                <label>Timezone Name:</label>
                <span>{{ formatValue(sdkData.location.timezoneName) }}</span>
              </div>
              <div class="data-item">
                <label>Timezone ID:</label>
                <span>{{ formatValue(sdkData.location.timezoneId) }}</span>
              </div>
              <div class="data-item">
                <label>Timezone Offset:</label>
                <span>{{ formatValue(sdkData.location.timezoneOffset) }}</span>
              </div>
              <div class="data-item">
                <label>Language Code:</label>
                <span>{{ formatValue(sdkData.location.languageCode) }}</span>
              </div>
            </div>
          </div>

          <!-- Content Information -->
          <div class="data-section">
            <h3>Content/Preferences Information</h3>
            <div class="data-grid">
              <div class="data-item">
                <label>Preferences Available:</label>
                <span>{{ formatValue(sdkData.content.prefsAvailable) }}</span>
              </div>
              <div class="data-item">
                <label>Preferences Type:</label>
                <span>{{ formatValue(sdkData.content.prefsType) }}</span>
              </div>
            </div>
          </div>

          <!-- System Information -->
          <div class="data-section">
            <h3>System Information</h3>
            <div class="data-grid">
              <div class="data-item">
                <label>Revel Root Path:</label>
                <span class="long-text">{{
                  formatValue(sdkData.system.revelRoot)
                }}</span>
              </div>
              <div class="data-item">
                <label>Command Map:</label>
                <span class="long-text">{{
                  formatValue(sdkData.system.commandMap)
                }}</span>
              </div>
            </div>
          </div>

          <!-- Display Information -->
          <div class="data-section">
            <h3>Display/Visualization Information</h3>
            <div class="data-grid">
              <div class="data-item">
                <label>Width:</label>
                <span>{{ formatValue(sdkData.display.width) }}</span>
              </div>
              <div class="data-item">
                <label>Height:</label>
                <span>{{ formatValue(sdkData.display.height) }}</span>
              </div>
              <div class="data-item">
                <label>Duration (ms):</label>
                <span>{{ formatValue(sdkData.display.duration) }}</span>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Client Actions Section -->
      <div class="actions-container">
        <h2>Client Actions</h2>

        <div class="actions-grid">
          <!-- Send Command -->
          <div class="action-card">
            <h3>Send Command</h3>
            <div class="input-group">
              <label>Command Name:</label>
              <input
                v-model="actionInputs.command.name"
                type="text"
                placeholder="reload"
              />
            </div>
            <div class="input-group">
              <label>Argument:</label>
              <input
                v-model="actionInputs.command.arg"
                type="text"
                placeholder="Optional argument"
              />
            </div>
            <button @click="executeCommand" class="action-btn">
              Send Command
            </button>
          </div>

          <!-- Send Remote Command -->
          <div class="action-card">
            <h3>Send Remote Command</h3>
            <div class="input-group">
              <label>Device Keys (comma-separated):</label>
              <input
                v-model="actionInputs.remoteCommand.deviceKeys"
                type="text"
                placeholder="device1,device2"
              />
            </div>
            <div class="input-group">
              <label>Command Name:</label>
              <input
                v-model="actionInputs.remoteCommand.name"
                type="text"
                placeholder="reload"
              />
            </div>
            <div class="input-group">
              <label>Argument:</label>
              <input
                v-model="actionInputs.remoteCommand.arg"
                type="text"
                placeholder="Optional argument"
              />
            </div>
            <button @click="executeRemoteCommand" class="action-btn">
              Send Remote Command
            </button>
          </div>

          <!-- Track Event -->
          <div class="action-card">
            <h3>Track Event</h3>
            <div class="input-group">
              <label>Event Name:</label>
              <input
                v-model="actionInputs.track.eventName"
                type="text"
                placeholder="test_event"
              />
            </div>
            <div class="input-group">
              <label>Properties (JSON):</label>
              <textarea
                v-model="actionInputs.track.properties"
                placeholder='{"key": "value"}'
              ></textarea>
            </div>
            <button @click="executeTrack" class="action-btn">
              Track Event
            </button>
          </div>

          <!-- Time Event -->
          <div class="action-card">
            <h3>Time Event</h3>
            <div class="input-group">
              <label>Event Name:</label>
              <input
                v-model="actionInputs.timeEvent.eventName"
                type="text"
                placeholder="timed_test"
              />
            </div>
            <button @click="executeTimeEvent" class="action-btn">
              Start Timed Event
            </button>
          </div>

          <!-- New Session -->
          <div class="action-card">
            <h3>New Session</h3>
            <div class="input-group">
              <label>Session ID (optional):</label>
              <input
                v-model="actionInputs.newSession.id"
                type="text"
                placeholder="Auto-generated if empty"
              />
            </div>
            <button @click="executeNewSession" class="action-btn">
              New Session
            </button>
          </div>

          <!-- Callback -->
          <div class="action-card">
            <h3>Callback</h3>
            <div class="input-group">
              <label>Arguments (comma-separated):</label>
              <input
                v-model="actionInputs.callback.args"
                type="text"
                placeholder="arg1, arg2, arg3"
              />
            </div>
            <button @click="executeCallback" class="action-btn">
              Execute Callback
            </button>
          </div>

          <!-- Finish -->
          <div class="action-card">
            <h3>Finish</h3>
            <p>
              Signal to the player that this app has finished its visualization.
            </p>
            <button @click="executeFinish" class="action-btn finish-btn">
              Finish
            </button>
          </div>
        </div>

        <!-- Action Results -->
        <div class="results-section">
          <div class="results-header">
            <h3>Action Results</h3>
            <button @click="clearActionResults" class="clear-btn">
              Clear Results
            </button>
          </div>
          <div class="results-list" v-if="actionResults.length > 0">
            <div
              v-for="result in actionResults"
              :key="result.timestamp"
              :class="['result-item', result.status]"
            >
              <div class="result-time">{{ result.timestamp }}</div>
              <div class="result-action">{{ result.action }}</div>
              <div class="result-message">{{ result.result }}</div>
            </div>
          </div>
          <div v-else class="no-results">No actions executed yet</div>
        </div>
      </div>
    </div>
  </main>
</template>

<style scoped>
header {
  line-height: 1.5;
  background-color: #1a1a1a;
  color: #e0e0e0;
  text-align: center;
  padding: 1rem;
}

.logo {
  display: block;
  margin: 0 auto 1rem;
  filter: brightness(0.8);
}

@media (min-width: 1024px) {
  header {
    display: flex;
    flex-direction: column;
    align-items: center;
    padding: 1.5rem;
    background-color: #1a1a1a;
  }

  .logo {
    margin: 0 0 1rem 0;
  }

  header .wrapper {
    display: flex;
    justify-content: center;
    align-items: center;
  }
}

/* Client Actions Styles */
.actions-container {
  width: 100%;
  max-width: 1200px;
  padding: 1rem;
  background-color: #2a2a2a;
  border: 1px solid #404040;
  border-radius: 8px;
  flex-shrink: 0;
}

/* SDK Demo Styles */
.sdk-container {
  width: 100%;
  max-width: 1200px;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 1rem;
  box-sizing: border-box;
  overflow-y: auto;
  background-color: #1a1a1a;
  color: #e0e0e0;
}

.sdk-container h2 {
  text-align: center;
  color: #ffffff;
  margin: 0 0 1rem 0;
  font-size: 1.3rem;
  flex-shrink: 0;
}

.loading {
  text-align: center;
  font-size: 1.2rem;
  color: #b0b0b0;
  padding: 2rem;
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
}

.error-section {
  background-color: #2d1b1b;
  border: 1px solid #5d2f2f;
  border-radius: 8px;
  padding: 1rem;
  margin-bottom: 1rem;
  flex-shrink: 0;
}

.error-section h3 {
  color: #ff6b6b;
  margin-top: 0;
}

.error-list {
  margin-top: 1rem;
}

.error-item {
  background-color: #3d2020;
  padding: 0.5rem;
  margin: 0.5rem 0;
  border-radius: 4px;
  font-family: monospace;
  font-size: 0.9rem;
  color: #ffcccc;
}

.sdk-data {
  flex: 1;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  width: 100%;
  max-width: 1200px;
  align-items: center;
  margin-bottom: 1rem;
}

.data-section {
  background-color: #2a2a2a;
  border: 1px solid #404040;
  border-radius: 8px;
  padding: 0.75rem;
  flex-shrink: 0;
  width: 100%;
}

.data-section h3 {
  color: #ffffff;
  margin: 0 0 0.5rem 0;
  font-size: 1rem;
  border-bottom: 2px solid #505050;
  padding-bottom: 0.25rem;
}

.data-grid {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  justify-content: center;
}

.data-item {
  background-color: #1e1e1e;
  border: 1px solid #505050;
  border-radius: 4px;
  padding: 0.4rem;
  display: flex;
  flex-direction: column;
  gap: 0.2rem;
  flex: 1;
  min-width: 180px;
  max-width: 250px;
}

.data-item label {
  font-weight: 600;
  color: #b0b0b0;
  font-size: 0.8rem;
}

.data-item span {
  color: #e0e0e0;
  font-family: monospace;
  font-size: 0.75rem;
  word-break: break-all;
  background-color: #333333;
  padding: 0.25rem 0.5rem;
  border-radius: 2px;
}

.data-item span.long-text {
  max-height: 80px;
  overflow-y: auto;
  white-space: pre-wrap;
}

/* Client Actions Styles */
.actions-container {
  width: 100%;
  max-width: 1200px;
  padding: 0.75rem;
  background-color: #2a2a2a;
  border: 1px solid #404040;
  border-radius: 8px;
  flex-shrink: 0;
}

.actions-container h2 {
  color: #ffffff;
  text-align: center;
  margin: 0 0 1.5rem 0;
  font-size: 1.3rem;
}

.actions-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 0.5rem;
  margin-bottom: 1rem;
}

.action-card {
  background-color: #1e1e1e;
  border: 1px solid #505050;
  border-radius: 6px;
  padding: 0.6rem;
}

.action-card h3 {
  color: #ffffff;
  margin: 0 0 0.6rem 0;
  font-size: 0.85rem;
  border-bottom: 1px solid #505050;
  padding-bottom: 0.3rem;
}

.input-group {
  margin-bottom: 0.4rem;
}

.input-group label {
  display: block;
  color: #b0b0b0;
  font-size: 0.7rem;
  margin-bottom: 0.15rem;
  font-weight: 500;
}

.input-group input,
.input-group textarea {
  width: 100%;
  padding: 0.3rem;
  background-color: #333333;
  border: 1px solid #505050;
  border-radius: 3px;
  color: #e0e0e0;
  font-size: 0.7rem;
  font-family: monospace;
  box-sizing: border-box;
}

.input-group input:focus,
.input-group textarea:focus {
  outline: none;
  border-color: #007acc;
  box-shadow: 0 0 0 2px rgba(0, 122, 204, 0.2);
}

.input-group textarea {
  height: 35px;
  resize: vertical;
}

.action-btn {
  width: 100%;
  padding: 0.4rem;
  background-color: #007acc;
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 0.7rem;
  font-weight: 500;
  cursor: pointer;
  transition: background-color 0.2s;
}

.action-btn:hover {
  background-color: #005a9e;
}

.action-btn:active {
  background-color: #004485;
}

.finish-btn {
  background-color: #dc3545;
}

.finish-btn:hover {
  background-color: #c82333;
}

.results-section {
  background-color: #1e1e1e;
  border: 1px solid #505050;
  border-radius: 6px;
  padding: 0.6rem;
}

.results-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 0.6rem;
}

.results-header h3 {
  color: #ffffff;
  margin: 0;
  font-size: 0.85rem;
}

.clear-btn {
  padding: 0.25rem 0.5rem;
  background-color: #6c757d;
  color: white;
  border: none;
  border-radius: 3px;
  font-size: 0.65rem;
  cursor: pointer;
}

.clear-btn:hover {
  background-color: #5a6268;
}

.results-list {
  max-height: 300px;
  overflow-y: auto;
}

.result-item {
  padding: 0.75rem;
  margin-bottom: 0.5rem;
  border-radius: 4px;
  border-left: 3px solid;
}

.result-item.success {
  background-color: #1e3a1e;
  border-left-color: #28a745;
}

.result-item.error {
  background-color: #3a1e1e;
  border-left-color: #dc3545;
}

.result-time {
  font-size: 0.7rem;
  color: #888;
  margin-bottom: 0.25rem;
}

.result-action {
  font-weight: 600;
  color: #ffffff;
  font-size: 0.8rem;
  margin-bottom: 0.25rem;
}

.result-message {
  font-size: 0.75rem;
  color: #e0e0e0;
  font-family: monospace;
  word-break: break-word;
}

.no-results {
  text-align: center;
  color: #888;
  font-style: italic;
  padding: 2rem;
}

/* Custom scrollbar for dark theme */
.sdk-data::-webkit-scrollbar,
.data-item span.long-text::-webkit-scrollbar {
  width: 8px;
}

.sdk-data::-webkit-scrollbar-track,
.data-item span.long-text::-webkit-scrollbar-track {
  background: #2a2a2a;
}

.sdk-data::-webkit-scrollbar-thumb,
.data-item span.long-text::-webkit-scrollbar-thumb {
  background: #505050;
  border-radius: 4px;
}

.sdk-data::-webkit-scrollbar-thumb:hover,
.data-item span.long-text::-webkit-scrollbar-thumb:hover {
  background: #606060;
}

/* Responsive adjustments */
@media (max-width: 768px) {
  .sdk-container {
    padding: 0.5rem;
  }

  .data-grid {
    flex-direction: column;
    align-items: center;
  }

  .data-item {
    min-width: unset;
    max-width: 100%;
    width: 100%;
  }

  .sdk-container h2 {
    font-size: 1.25rem;
  }
}

/* Show header and adjust main padding */
header {
  line-height: 1.5;
  background-color: #1a1a1a;
  padding: 1rem;
}

main {
  padding: 0;
  margin: 0;
  height: calc(100vh - 200px);
  background-color: #1a1a1a;
}

/* Main Layout - Vertical Flow with Centered Content */
.main-layout {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1.5rem;
  padding: 1rem;
  box-sizing: border-box;
  min-height: calc(100vh - 200px);
  width: 100%;
}
</style>
