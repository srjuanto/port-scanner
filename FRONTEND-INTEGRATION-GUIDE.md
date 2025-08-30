# 🎯 Port Scanner Frontend Integration Guide

Panduan lengkap untuk frontend developer yang ingin mengintegrasikan aplikasi mereka dengan Port Scanner Backend API ini.

## 📋 Overview

Backend ini menyediakan **RESTful API** dan **Server-Sent Events (SSE)** untuk port scanning functionality. Cocok untuk integrasi dengan:
- React, Vue, Angular, atau framework frontend lainnya
- Mobile apps (React Native, Flutter)
- Desktop apps (Electron, Tauri)
- Static sites dengan JavaScript

## 🌐 Base URL

**Local Development**: `http://localhost:3000`
**Production (Vercel)**: `https://port-forwarding-test-jyhx.vercel.app/`

---

## 📡 API Endpoints

### 1. 🔍 Single Port Check

**Endpoint**: `POST /api/check-port`

**Request Body**:
```json
{
  "host": "google.com",
  "port": 80,
  "protocol": "tcp"
}
```

**Response**:
```json
{
  "host": "google.com",
  "port": 80,
  "protocol": "tcp",
  "isOpen": true,
  "responseTime": 45,
  "timestamp": "2025-08-19T06:40:38.107Z",
  "error": null
}
```

**Frontend Implementation**:
```javascript
async function checkSinglePort(host, port, protocol = 'tcp') {
  try {
    const response = await fetch('/api/check-port', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({ host, port, protocol })
    });
    
    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`);
    }
    
    const result = await response.json();
    return result;
  } catch (error) {
    console.error('Port check failed:', error);
    throw error;
  }
}

// Usage
checkSinglePort('google.com', 80)
  .then(result => {
    console.log(`Port ${result.port} is ${result.isOpen ? 'OPEN' : 'CLOSED'}`);
    console.log(`Response time: ${result.responseTime}ms`);
  });
```

---

### 2. 🚀 Port Scanning

**Endpoint**: `POST /api/scan-ports`

#### Common Ports Scan
```json
{
  "host": "google.com",
  "scanType": "common"
}
```

#### Port Range Scan
```json
{
  "host": "example.com", 
  "scanType": "range",
  "startPort": 1,
  "endPort": 100
}
```

#### Custom Ports Scan
```json
{
  "host": "example.com",
  "scanType": "custom", 
  "ports": [80, 443, 8080, 8443]
}
```

**Response**:
```json
{
  "success": true,
  "host": "google.com",
  "scanType": "common",
  "protocol": "tcp",
  "results": [
    {
      "host": "google.com",
      "port": 80,
      "protocol": "tcp", 
      "isOpen": true,
      "responseTime": 30,
      "timestamp": "2025-08-19T06:41:51.388Z",
      "error": null
    }
  ],
  "summary": {
    "totalScanned": 23,
    "openPorts": 2,
    "closedPorts": 21,
    "duration": 1250
  }
}
```

**Frontend Implementation**:
```javascript
async function scanPorts(host, scanConfig) {
  try {
    const response = await fetch('/api/scan-ports', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({
        host,
        ...scanConfig
      })
    });
    
    if (!response.ok) {
      const error = await response.json();
      throw new Error(error.error || `HTTP error! status: ${response.status}`);
    }
    
    return await response.json();
  } catch (error) {
    console.error('Port scan failed:', error);
    throw error;
  }
}

// Usage Examples:

// 1. Common ports scan
scanPorts('google.com', { scanType: 'common' })
  .then(result => {
    console.log(`Scan completed: ${result.summary.openPorts}/${result.summary.totalScanned} ports open`);
    result.results.forEach(port => {
      if (port.isOpen) {
        console.log(`✅ ${port.port}/tcp - ${port.responseTime}ms`);
      }
    });
  });

// 2. Port range scan
scanPorts('example.com', {
  scanType: 'range',
  startPort: 80,
  endPort: 90
});

// 3. Custom ports scan  
scanPorts('example.com', {
  scanType: 'custom',
  ports: [22, 80, 443, 3389, 5432]
});
```

---

### 3. 📊 Statistics

**Endpoint**: `GET /api/stats`

**Response**:
```json
{
  "totalConnections": 15,
  "activeConnections": 3,
  "bytesTransferred": 1024000,
  "activeForwards": 0,
  "system": {
    "cpu": { "usage": 25 },
    "memory": {
      "total": 8301043712,
      "used": 4150521856,
      "usage": 50
    },
    "server": {
      "uptime": 3600,
      "nodeVersion": "v22.18.0",
      "platform": "win32",
      "activeStreams": 3
    }
  },
  "timestamp": "2025-08-19T06:39:45.493Z"
}
```

**Frontend Implementation**:
```javascript
async function getStats() {
  try {
    const response = await fetch('/api/stats');
    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`);
    }
    return await response.json();
  } catch (error) {
    console.error('Failed to get stats:', error);
    throw error;
  }
}

// Auto-refresh stats every 5 seconds
function startStatsMonitoring(callback) {
  const interval = setInterval(async () => {
    try {
      const stats = await getStats();
      callback(stats);
    } catch (error) {
      console.error('Stats update failed:', error);
    }
  }, 5000);
  
  return () => clearInterval(interval); // Return cleanup function
}

// Usage
const stopMonitoring = startStatsMonitoring((stats) => {
  document.getElementById('cpu-usage').textContent = stats.system.cpu.usage + '%';
  document.getElementById('memory-usage').textContent = stats.system.memory.usage + '%';
  document.getElementById('active-connections').textContent = stats.activeConnections;
});
```

---

## 🔥 Real-time Updates dengan Server-Sent Events (SSE)

### SSE Connection Setup

**Endpoint**: `GET /api/stream`

**Frontend Implementation**:
```javascript
class PortScannerSSE {
  constructor(baseURL = '') {
    this.baseURL = baseURL;
    this.eventSource = null;
    this.reconnectAttempts = 0;
    this.maxReconnectAttempts = 5;
    this.reconnectDelay = 3000;
    this.listeners = {};
  }
  
  connect() {
    this.eventSource = new EventSource(`${this.baseURL}/api/stream`);
    
    this.eventSource.onopen = () => {
      console.log('✅ SSE Connected');
      this.reconnectAttempts = 0;
      this.emit('connectionStatusChanged', 'connected');
    };
    
    this.eventSource.onmessage = (event) => {
      try {
        const data = JSON.parse(event.data);
        this.handleMessage(data);
      } catch (error) {
        console.error('Error parsing SSE message:', error);
      }
    };
    
    this.eventSource.onerror = (error) => {
      console.error('❌ SSE Error:', error);
      this.emit('connectionStatusChanged', 'disconnected');
      this.handleReconnection();
    };
  }
  
  handleMessage(data) {
    const { type, ...payload } = data;
    this.emit(type, payload);
  }
  
  handleReconnection() {
    if (this.reconnectAttempts < this.maxReconnectAttempts) {
      this.reconnectAttempts++;
      console.log(`🔄 Reconnecting... Attempt ${this.reconnectAttempts}/${this.maxReconnectAttempts}`);
      
      setTimeout(() => {
        this.connect();
      }, this.reconnectDelay);
    } else {
      console.error('❌ Max reconnection attempts reached');
      this.emit('connectionStatusChanged', 'failed');
    }
  }
  
  on(event, callback) {
    if (!this.listeners[event]) {
      this.listeners[event] = [];
    }
    this.listeners[event].push(callback);
  }
  
  off(event, callback) {
    if (this.listeners[event]) {
      this.listeners[event] = this.listeners[event].filter(cb => cb !== callback);
    }
  }
  
  emit(event, data) {
    if (this.listeners[event]) {
      this.listeners[event].forEach(callback => callback(data));
    }
  }
  
  disconnect() {
    if (this.eventSource) {
      this.eventSource.close();
      this.eventSource = null;
    }
  }
}

// Usage
const scanner = new PortScannerSSE();

// Setup event listeners
scanner.on('connected', (data) => {
  console.log('Connected with stream ID:', data.streamId);
  updateConnectionStatus('connected');
});

scanner.on('stats', (data) => {
  updateStatsDisplay(data.data);
});

scanner.on('scanStarted', (data) => {
  console.log(`Scan started for ${data.data.host} - ${data.data.totalPorts} ports`);
  showProgressBar(true);
  resetResults();
});

scanner.on('scanProgress', (data) => {
  const { progress, completed, total } = data.data;
  updateProgressBar(progress, completed, total);
});

scanner.on('scanComplete', (data) => {
  const { results, summary } = data.data;
  hideProgressBar();
  displayResults(results, summary);
  console.log(`Scan completed: ${summary.openPorts}/${summary.totalScanned} ports open`);
});

scanner.on('portCheckResult', (data) => {
  displaySingleResult(data.data);
});

scanner.on('connectionStatusChanged', (status) => {
  updateConnectionStatus(status);
});

// Connect
scanner.connect();

// Cleanup on page unload
window.addEventListener('beforeunload', () => {
  scanner.disconnect();
});
```

---

### 🎨 UI Implementation Examples

#### Connection Status Indicator
```javascript
function updateConnectionStatus(status) {
  const statusElement = document.getElementById('connection-status');
  const statusMap = {
    'connected': { text: 'Online', class: 'status-online', color: 'green' },
    'disconnected': { text: 'Connecting...', class: 'status-connecting', color: 'yellow' },
    'failed': { text: 'Offline', class: 'status-offline', color: 'red' }
  };
  
  const config = statusMap[status] || statusMap.failed;
  statusElement.textContent = config.text;
  statusElement.className = config.class;
  statusElement.style.color = config.color;
}
```

#### Progress Bar Implementation
```javascript
function updateProgressBar(progress, completed, total) {
  const progressBar = document.getElementById('progress-bar');
  const progressText = document.getElementById('progress-text');
  
  progressBar.style.width = `${progress}%`;
  progressText.textContent = `Scanning... ${progress}% (${completed}/${total})`;
}

function showProgressBar(show) {
  const container = document.getElementById('progress-container');
  container.style.display = show ? 'block' : 'none';
}
```

#### Results Display
```javascript
function displayResults(results, summary) {
  const container = document.getElementById('results-container');
  container.innerHTML = `
    <div class="summary">
      <h3>Scan Summary</h3>
      <p>Total: ${summary.totalScanned} | Open: ${summary.openPorts} | Closed: ${summary.closedPorts}</p>
      <p>Duration: ${summary.duration}ms</p>
    </div>
    <div class="results-list">
      ${results.map(result => `
        <div class="result-item ${result.isOpen ? 'open' : 'closed'}">
          <span class="port">${result.port}/${result.protocol}</span>
          <span class="status">${result.isOpen ? 'OPEN' : 'CLOSED'}</span>
          <span class="response-time">${result.responseTime}ms</span>
        </div>
      `).join('')}
    </div>
  `;
}
```

---

## 🎯 Complete Frontend Integration Example

### React Hooks Implementation

```javascript
// usePortScanner.js
import { useState, useEffect, useCallback } from 'react';

export function usePortScanner(baseURL = '') {
  const [connectionStatus, setConnectionStatus] = useState('disconnected');
  const [scanProgress, setScanProgress] = useState({ progress: 0, completed: 0, total: 0 });
  const [scanResults, setScanResults] = useState([]);
  const [isScanning, setIsScanning] = useState(false);
  const [stats, setStats] = useState({});
  
  // Initialize SSE connection
  useEffect(() => {
    const scanner = new PortScannerSSE(baseURL);
    
    scanner.on('connected', () => setConnectionStatus('connected'));
    scanner.on('connectionStatusChanged', setConnectionStatus);
    scanner.on('stats', (data) => setStats(data.data));
    scanner.on('scanStarted', () => {
      setIsScanning(true);
      setScanResults([]);
      setScanProgress({ progress: 0, completed: 0, total: 0 });
    });
    scanner.on('scanProgress', (data) => setScanProgress(data.data));
    scanner.on('scanComplete', (data) => {
      setIsScanning(false);
      setScanResults(data.data.results);
    });
    scanner.on('portCheckResult', (data) => {
      setScanResults(prev => [data.data, ...prev]);
    });
    
    scanner.connect();
    
    return () => scanner.disconnect();
  }, [baseURL]);
  
  // API functions
  const checkPort = useCallback(async (host, port, protocol = 'tcp') => {
    const response = await fetch(`${baseURL}/api/check-port`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ host, port, protocol })
    });
    return response.json();
  }, [baseURL]);
  
  const scanPorts = useCallback(async (host, scanConfig) => {
    const response = await fetch(`${baseURL}/api/scan-ports`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ host, ...scanConfig })
    });
    return response.json();
  }, [baseURL]);
  
  return {
    // State
    connectionStatus,
    scanProgress,
    scanResults,
    isScanning,
    stats,
    // Actions
    checkPort,
    scanPorts
  };
}

// PortScannerComponent.jsx
import React, { useState } from 'react';
import { usePortScanner } from './usePortScanner';

export function PortScannerComponent() {
  const [host, setHost] = useState('google.com');
  const [port, setPort] = useState('80');
  
  const {
    connectionStatus,
    scanProgress,
    scanResults,
    isScanning,
    stats,
    checkPort,
    scanPorts
  } = usePortScanner();
  
  const handleSingleCheck = async () => {
    try {
      await checkPort(host, parseInt(port));
    } catch (error) {
      console.error('Check failed:', error);
    }
  };
  
  const handleScan = async () => {
    try {
      await scanPorts(host, { scanType: 'common' });
    } catch (error) {
      console.error('Scan failed:', error);
    }
  };
  
  return (
    <div className="port-scanner">
      <div className="connection-status">
        Status: <span className={`status-${connectionStatus}`}>{connectionStatus}</span>
      </div>
      
      <div className="controls">
        <input 
          value={host} 
          onChange={(e) => setHost(e.target.value)} 
          placeholder="Host"
        />
        <input 
          value={port} 
          onChange={(e) => setPort(e.target.value)} 
          placeholder="Port"
          type="number"
        />
        <button onClick={handleSingleCheck}>Check Port</button>
        <button onClick={handleScan} disabled={isScanning}>
          {isScanning ? 'Scanning...' : 'Scan Common Ports'}
        </button>
      </div>
      
      {isScanning && (
        <div className="progress">
          <div className="progress-bar">
            <div 
              className="progress-fill" 
              style={{ width: `${scanProgress.progress}%` }}
            />
          </div>
          <div>{scanProgress.progress}% ({scanProgress.completed}/{scanProgress.total})</div>
        </div>
      )}
      
      <div className="results">
        {scanResults.map((result, index) => (
          <div key={index} className={`result ${result.isOpen ? 'open' : 'closed'}`}>
            {result.host}:{result.port} - {result.isOpen ? 'OPEN' : 'CLOSED'} ({result.responseTime}ms)
          </div>
        ))}
      </div>
      
      <div className="stats">
        <div>Active Connections: {stats.activeConnections || 0}</div>
        <div>Total Connections: {stats.totalConnections || 0}</div>
      </div>
    </div>
  );
}
```

---

## 🔧 Configuration & Customization

### Environment Variables
```javascript
// config.js
export const API_CONFIG = {
  baseURL: process.env.REACT_APP_API_URL || 'http://localhost:3000',
  timeout: 30000,
  retries: 3
};
```

### Error Handling
```javascript
class APIError extends Error {
  constructor(message, status, response) {
    super(message);
    this.status = status;
    this.response = response;
  }
}

async function apiRequest(endpoint, options = {}) {
  const response = await fetch(endpoint, {
    timeout: API_CONFIG.timeout,
    ...options
  });
  
  if (!response.ok) {
    const error = await response.json().catch(() => ({}));
    throw new APIError(
      error.error || `HTTP ${response.status}`,
      response.status,
      error
    );
  }
  
  return response.json();
}
```

---

## 📱 Platform-Specific Integration

### Vue.js
```javascript
// composables/usePortScanner.js
import { ref, onMounted, onUnmounted } from 'vue';

export function usePortScanner() {
  const connectionStatus = ref('disconnected');
  const scanResults = ref([]);
  const isScanning = ref(false);
  let scanner = null;
  
  onMounted(() => {
    scanner = new PortScannerSSE();
    scanner.on('connected', () => connectionStatus.value = 'connected');
    scanner.on('scanStarted', () => isScanning.value = true);
    scanner.on('scanComplete', (data) => {
      isScanning.value = false;
      scanResults.value = data.data.results;
    });
    scanner.connect();
  });
  
  onUnmounted(() => {
    scanner?.disconnect();
  });
  
  return { connectionStatus, scanResults, isScanning };
}
```

### Angular Service
```typescript
// port-scanner.service.ts
import { Injectable } from '@angular/core';
import { BehaviorSubject, Observable } from 'rxjs';

@Injectable({ providedIn: 'root' })
export class PortScannerService {
  private scanner: PortScannerSSE;
  private connectionStatus$ = new BehaviorSubject<string>('disconnected');
  private scanResults$ = new BehaviorSubject<any[]>([]);
  
  constructor() {
    this.scanner = new PortScannerSSE();
    this.setupListeners();
    this.scanner.connect();
  }
  
  private setupListeners() {
    this.scanner.on('connected', () => this.connectionStatus$.next('connected'));
    this.scanner.on('scanComplete', (data) => this.scanResults$.next(data.data.results));
  }
  
  getConnectionStatus(): Observable<string> {
    return this.connectionStatus$.asObservable();
  }
  
  getScanResults(): Observable<any[]> {
    return this.scanResults$.asObservable();
  }
  
  async scanPorts(host: string, config: any): Promise<any> {
    // Implementation
  }
}
```

---

## 🚀 Performance Tips

1. **Connection Pooling**: Reuse SSE connection across components
2. **Debounce API Calls**: Prevent rapid successive requests
3. **Lazy Loading**: Load scanner only when needed
4. **Error Boundaries**: Implement proper error handling
5. **Memory Management**: Clean up listeners and connections

---

## 🔍 Testing

### API Testing
```javascript
// test-api.js
describe('Port Scanner API', () => {
  test('should check single port', async () => {
    const result = await checkPort('google.com', 80);
    expect(result.host).toBe('google.com');
    expect(result.port).toBe(80);
    expect(typeof result.isOpen).toBe('boolean');
  });
  
  test('should scan multiple ports', async () => {
    const result = await scanPorts('google.com', { scanType: 'common' });
    expect(result.success).toBe(true);
    expect(Array.isArray(result.results)).toBe(true);
  });
});
```

### SSE Testing
```javascript
// test-sse.js
describe('SSE Connection', () => {
  test('should connect and receive messages', (done) => {
    const scanner = new PortScannerSSE();
    scanner.on('connected', (data) => {
      expect(data.streamId).toBeDefined();
      scanner.disconnect();
      done();
    });
    scanner.connect();
  });
});
```

---

## 📚 Additional Resources

- **Next.js Documentation**: [nextjs.org/docs](https://nextjs.org/docs)
- **Server-Sent Events**: [MDN SSE Guide](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events)
- **Fetch API**: [MDN Fetch Reference](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)
- **WebSocket vs SSE**: [Comparison Guide](https://ably.com/blog/websockets-vs-sse)

---

## 🆘 Troubleshooting

### Common Issues:

1. **CORS Errors**: Pastikan backend mengizinkan origin frontend
2. **SSE Connection Failed**: Check network/firewall settings
3. **API Timeouts**: Adjust timeout values untuk scan besar
4. **Memory Leaks**: Pastikan disconnect SSE saat unmount

### Debug Mode:
```javascript
// Enable debug logging
window.PORT_SCANNER_DEBUG = true;
```

---

**🎉 Happy Coding!** Dengan guide ini, Anda bisa mengintegrasikan Port Scanner backend dengan frontend framework apapun dengan mudah dan efisien.