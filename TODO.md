# TODO: Add WebSocket Connection Option Similar to UART

## Steps to Complete:
- [ ] Add WebSocket state variables (ws, wsStatus, wsUrl) to src/App.js
- [ ] Add UI elements for WebSocket (input field for URL, connect/disconnect buttons, status display)
- [ ] Implement connectWebSocket function with event handlers (onopen, onmessage, onclose, onerror)
- [ ] Implement disconnectWebSocket function to close connection and reset state
- [ ] Handle WebSocket messages: buffer data, extract complete messages using regex, call parseDeviceInfo
- [ ] Ensure WebSocket and UART can coexist without conflicts
- [ ] Update status and deviceInfo on connect/disconnect
- [ ] Test WebSocket connection and data parsing
- [ ] Verify UI updates and integration with existing features
