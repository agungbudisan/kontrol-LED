# Kontrol LED via ThingSpeak

A simple web-based interface to control LED devices remotely using the ThingSpeak IoT platform.

**Live Demo:** [https://kontrol-led.vercel.app](https://kontrol-led.vercel.app)

## 📋 Overview

Kontrol LED is a lightweight HTML/CSS/JavaScript application that allows you to control up to 2 LED devices remotely through the ThingSpeak API. Simply click the ON/OFF buttons to send commands to your connected hardware.

## ✨ Features

- 🔘 Simple and intuitive UI for controlling multiple LEDs
- 📡 Real-time communication with ThingSpeak API
- 🎨 Responsive design with green (ON) and red (OFF) button states
- 📱 Mobile-friendly interface
- ⚡ Instant feedback with status updates
- 🌐 Works in any modern web browser

## 🚀 Getting Started

### Prerequisites

- A ThingSpeak account ([thingspeak.com](https://thingspeak.com))
- A Write API Key from ThingSpeak
- A web server or hosting platform (or just open the HTML file locally)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/agungbudisan/kontrol-LED.git
   cd kontrol-LED
   ```

2. **Configure ThingSpeak API Key**
   
   Open `index.html` and replace the `WRITE_API_KEY` with your ThingSpeak Write API Key:
   ```javascript
   const WRITE_API_KEY = "YOUR_API_KEY_HERE";
   ```

3. **Deploy or Run Locally**
   
   - **Local:** Simply open `index.html` in your web browser
   - **Web Server:** Upload `index.html` to your web hosting service
   - **Vercel:** Connect your GitHub repository to Vercel for automatic deployment

## 📖 Usage

1. Open the application in your web browser
2. Click the **ON** button to turn on an LED
3. Click the **OFF** button to turn off an LED
4. Status messages will appear confirming successful commands or showing errors

### Button Actions

- **LED 1 ON** - Sets field1 to 1 on ThingSpeak
- **LED 1 OFF** - Sets field1 to 0 on ThingSpeak
- **LED 2 ON** - Sets field2 to 1 on ThingSpeak
- **LED 2 OFF** - Sets field2 to 0 on ThingSpeak

## 🔧 Configuration

### ThingSpeak Setup

1. Create a new channel on [ThingSpeak](https://thingspeak.com)
2. Set up two fields:
   - **Field 1** - For LED 1 control
   - **Field 2** - For LED 2 control
3. Get your Write API Key from the channel settings
4. Update the `WRITE_API_KEY` in `index.html`

### Hardware Integration

Connect your LED control device (Arduino, ESP8266, Raspberry Pi, etc.) to ThingSpeak and configure it to:
- Read from field1 for LED 1 control
- Read from field2 for LED 2 control
- Trigger relay/GPIO based on the field values (1 = ON, 0 = OFF)

## 📁 Project Structure

```
kontrol-LED/
├── index.html          # Main application file
└── README.md           # This file
```

## 🎨 UI Customization

You can customize the appearance by modifying the CSS in `index.html`:

- **Colors:** Change the hex values in `.on` and `.off` button classes
- **Layout:** Modify the flex/grid properties in `.led-control`
- **Fonts:** Update the font-family in the `body` style
- **Button Size:** Adjust padding and font-size in the `button` class

## 🐛 Troubleshooting

### "Gagal mengirim data ke ThingSpeak!" (Failed to send data)
- Verify your Write API Key is correct
- Check your internet connection
- Ensure ThingSpeak API is accessible

### "Error koneksi" (Connection Error)
- Check if you're connected to the internet
- Verify ThingSpeak service is running
- Check browser console for detailed error messages (F12)

### Buttons not responding
- Ensure JavaScript is enabled in your browser
- Check for any JavaScript errors in the browser console
- Verify the API key is correctly set

## 📝 License

This project is open source and available for personal and commercial use.

## 👤 Author

**Agung Budisan** - [GitHub](https://github.com/agungbudisan)

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Report bugs
- Suggest improvements
- Submit pull requests

## 📚 Resources

- [ThingSpeak Documentation](https://thingspeak.com/docs)
- [ThingSpeak HTTP API](https://thingspeak.com/docs/channels)
- [JavaScript Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)

---

**Made with ❤️ for IoT enthusiasts**
