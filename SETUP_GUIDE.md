# 🚀 Quick Setup Guide - Dual Backend Integration

## ✅ **What's Already Done**

Your React app now has a **dual-backend system** with:
- 🟢 **Hugging Face** as primary backend
- 🔵 **Local backend** as fallback (configurable)
- 🟡 **Sample data** as final fallback

## 🔧 **What You Need to Do**

### **Step 1: Update Your Backend URL**

Edit `src/config/backends.js` and change this line:
```javascript
baseURL: 'http://localhost:8000', // UPDATE THIS TO YOUR ACTUAL BACKEND URL
```

**Examples:**
- Local development: `http://localhost:3000`
- Production: `https://your-backend.com`
- Docker: `http://localhost:8080`

### **Step 2: Ensure Endpoint Compatibility**

Your backend should have these endpoints:
- `GET /health` - Health check
- `POST /query` - Query processing
- `GET /stats` - Statistics (optional)
- `GET /docs` - Documentation (optional)

### **Step 3: Test the Integration**

1. **Start your backend server**
2. **Start your React app**: `npm start`
3. **Visit `/api-test`** to monitor both backends
4. **Try the main chat interface** at `/main-geospatial-chat-interface`

## 🎯 **How It Works**

### **Automatic Behavior**
1. **Always tries Hugging Face first** ✅
2. **Falls back to your backend** if Hugging Face is down 🔄
3. **Uses sample data** if both backends fail 📱

### **User Experience**
- **Green indicator**: Using Hugging Face
- **Blue indicator**: Using your local backend
- **Yellow indicator**: Using sample data
- **Red indicator**: All backends offline

## 🧪 **Testing Scenarios**

### **Test 1: Both Backends Online**
- Hugging Face should be primary (green)
- Your backend available as fallback

### **Test 2: Hugging Face Offline**
- Should automatically switch to your backend (blue)
- No interruption to user experience

### **Test 3: Both Offline**
- Should use sample data (yellow)
- Clear indication of fallback mode

## 🔍 **Troubleshooting**

### **If Fallback Not Working**
1. Check the URL in `src/config/backends.js`
2. Verify your backend is running
3. Test `/health` endpoint manually
4. Check browser console for errors

### **If Switching Not Working**
1. Ensure both backends are healthy
2. Check endpoint compatibility
3. Verify response formats match

## 📱 **User Interface**

### **Main Chat Interface**
- Shows current backend status
- Automatic fallback indicators
- Real-time health monitoring

### **API Test Page**
- Monitor both backends
- Manual backend switching
- Health check results
- Query testing

## 🎉 **You're All Set!**

Your React app now has:
- ✅ **Hugging Face as primary backend**
- ✅ **Your existing backend as fallback**
- ✅ **Automatic failover system**
- ✅ **Real-time status monitoring**
- ✅ **Seamless user experience**

**No more single points of failure!** 🚀

---

**Need help?** Check the full documentation in `INTEGRATION_README.md` or visit the `/api-test` page for real-time monitoring.
