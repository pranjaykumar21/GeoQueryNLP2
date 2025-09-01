# Dual Backend Integration

This document describes the dual-backend integration system for the DelhiGeoChat frontend application.

## 🎯 **Backend Strategy**

The application now uses a **dual-backend approach**:

1. **🟢 Primary Backend**: Hugging Face Space (`https://lakshay911-geonlp.hf.space`)
2. **🔵 Fallback Backend**: Your existing local backend (configurable)
3. **🟡 Sample Data**: In-memory fallback when both backends are unavailable

## 🔧 **Backend Configuration**

### Primary Backend (Hugging Face)
- **Base URL**: `https://lakshay911-geonlp.hf.space`
- **Role**: Primary AI-powered geospatial backend
- **Priority**: Always tried first for all queries

### Fallback Backend (Your Existing Backend)
- **Base URL**: `http://localhost:8000` (configurable)
- **Role**: Local fallback for redundancy
- **Priority**: Used when primary backend is unavailable

## 📁 **Configuration Files**

### `src/config/backends.js`
```javascript
export const BACKEND_CONFIG = {
  PRIMARY: {
    name: 'Hugging Face',
    baseURL: 'https://lakshay911-geonlp.hf.space',
    // ... other config
  },
  FALLBACK: {
    name: 'Local Backend',
    baseURL: 'http://localhost:8000', // UPDATE THIS!
    // ... other config
  }
};
```

**⚠️ IMPORTANT**: Update the fallback backend URL in this file to match your actual backend!

## 🚀 **How It Works**

### 1. **Query Flow**
```
User Query → Try Hugging Face → Success? → Use Results
                ↓ (if fails)
            Try Local Backend → Success? → Use Results
                ↓ (if fails)
            Use Sample Data
```

### 2. **Automatic Fallback**
- **Always tries Hugging Face first** (your primary backend)
- **Automatically falls back** to local backend if needed
- **Uses sample data** only when both backends fail
- **Seamless user experience** with no interruption

### 3. **Real-time Monitoring**
- **Live status indicators** for both backends
- **Automatic health checks** on startup
- **Visual feedback** showing which backend is active
- **Manual backend switching** capability

## 🔌 **API Endpoints**

Both backends should implement the same endpoints:

- **`POST /query`** - Submit natural language queries
- **`GET /health`** - Health check endpoint
- **`GET /stats`** - Usage statistics
- **`GET /docs`** - API documentation

## 📱 **User Interface Features**

### **Status Indicators**
- **Green**: Hugging Face backend active
- **Blue**: Local backend active  
- **Yellow**: Using sample data
- **Red**: All backends offline

### **Backend Switching**
- **Automatic**: Based on health and availability
- **Manual**: Users can force switch between backends
- **Real-time**: Status updates without page refresh

## 🛠️ **Setup Instructions**

### 1. **Update Fallback Backend URL**
Edit `src/config/backends.js`:
```javascript
FALLBACK: {
  name: 'Local Backend',
  baseURL: 'http://your-actual-backend-url:port', // UPDATE THIS!
  // ...
}
```

### 2. **Ensure Endpoint Compatibility**
Your local backend should implement:
- Same endpoint structure as Hugging Face
- Compatible response format
- Health check endpoint

### 3. **Test the Integration**
Visit `/api-test` to:
- Monitor both backends
- Test automatic fallback
- Switch between backends manually
- View real-time status

## 🔍 **Testing the System**

### **Test Scenarios**

1. **Both Backends Online**
   - Hugging Face should be primary
   - Local backend available as fallback

2. **Hugging Face Offline**
   - Should automatically switch to local backend
   - User sees blue status indicator

3. **Both Backends Offline**
   - Should use sample data
   - User sees yellow status indicator

4. **Backend Recovery**
   - Should automatically detect when backends come back online
   - Can switch back to preferred backend

### **Sample Queries**
Try these to test the system:
- "Find hospitals near Connaught Place"
- "Show ATMs within 2km of India Gate"
- "Metro stations in Karol Bagh area"

## 📊 **Monitoring & Debugging**

### **Console Logs**
The system provides comprehensive logging:
- Backend health check results
- Automatic fallback triggers
- Query routing decisions
- Error details and recovery attempts

### **API Test Page**
Visit `/api-test` for:
- Real-time backend status
- Health check results
- Manual backend switching
- Query testing

## 🔧 **Customization**

### **Environment Variables**
You can override backend URLs using environment variables:
```bash
REACT_APP_FALLBACK_BACKEND_URL=http://your-production-backend.com
```

### **Adding More Backends**
Extend the configuration in `src/config/backends.js`:
```javascript
THIRD_BACKEND: {
  name: 'Cloud Backend',
  baseURL: 'https://your-cloud-backend.com',
  // ...
}
```

## 🚨 **Troubleshooting**

### **Common Issues**

1. **Fallback Backend Not Working**
   - Check URL in `src/config/backends.js`
   - Verify endpoint compatibility
   - Check network connectivity

2. **Automatic Fallback Not Triggering**
   - Verify health check endpoints
   - Check response format compatibility
   - Review console logs for errors

3. **Backend Switching Issues**
   - Ensure both backends are healthy
   - Check endpoint availability
   - Verify response format

### **Debug Steps**

1. **Check Console Logs** for detailed error information
2. **Visit `/api-test`** to monitor both backends
3. **Test Health Endpoints** manually
4. **Verify Network Requests** in browser dev tools

## 🎯 **Benefits of This System**

### **Reliability**
- **No single point of failure**
- **Automatic recovery** from backend issues
- **Seamless user experience** during outages

### **Performance**
- **Hugging Face as primary** for AI-powered queries
- **Local backend** for faster response times when available
- **Sample data** for instant demonstration

### **Flexibility**
- **Easy backend switching** for testing
- **Configurable endpoints** for different environments
- **Extensible architecture** for future backends

## 🔮 **Future Enhancements**

### **Planned Features**
- **Response caching** for improved performance
- **Load balancing** between multiple backends
- **Advanced health monitoring** with metrics
- **Backend performance analytics**

### **Integration Improvements**
- **WebSocket support** for real-time updates
- **GraphQL integration** for complex queries
- **Multi-region backend support**

## 📞 **Support**

For issues related to:
- **Frontend Integration**: Check the API test page and console logs
- **Hugging Face Backend**: Contact the Space maintainer
- **Local Backend**: Verify your backend configuration and endpoints
- **General Issues**: Review this troubleshooting guide

---

**🎉 Your React app now has a robust, production-ready dual-backend system with Hugging Face as the primary backend and your existing backend as a reliable fallback!**
