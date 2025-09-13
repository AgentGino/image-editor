# 🎨 Gemini AI Image Editor

A powerful web-based image editor that uses Google's Gemini AI to transform and enhance your images with natural language prompts. Create stunning edits, apply artistic styles, and iterate through multiple versions of your images - all powered by cutting-edge AI technology.

![Gemini AI Image Editor](https://img.shields.io/badge/AI-Powered-blue) ![Version](https://img.shields.io/badge/Version-1.0-green) ![License](https://img.shields.io/badge/License-MIT-yellow)

## ✨ Features

- 🤖 **AI-Powered Editing**: Transform images using natural language descriptions
- 📱 **Responsive Design**: Works seamlessly on desktop and mobile devices
- 🔄 **Version Control**: Keep track of multiple versions (V1, V2, V3...) of your edits
- 🎯 **Smart Prompt Enhancement**: AI-powered prompt suggestions for better results
- 💾 **Easy Downloads**: Download any version of your edited images
- 🌟 **Non-Destructive Editing**: All versions are preserved - never lose your work
- 🎨 **Pre-made Suggestions**: Quick-start buttons for common editing tasks

## 🚀 Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge)
- Google AI API key (see setup instructions below)
- Internet connection

### 🔑 Getting Your Google AI API Key

1. **Visit Google AI Studio**

   - Go to [https://aistudio.google.com/](https://aistudio.google.com/)
   - Sign in with your Google account
2. **Create a New API Key**

   - Click on "Get API Key" in the left sidebar
   - Click "Create API Key"
   - Choose "Create API key in new project" or select an existing project
   - Copy your API key and store it securely
3. **Important Notes**

   - Keep your API key private and secure
   - Don't share it publicly or commit it to version control
   - The key is stored locally in your browser only

### 📥 Installation

1. **Clone or Download**

   ```bash
   git clone https://github.com/AgentGino/image-editor.git
   cd image-editor
   ```
2. **Open in Browser**

   - Simply open `index.html` in your web browser
   - No server setup required - it's a pure client-side application
3. **Enter API Key**

   - On first launch, you'll be prompted to enter your Google AI API key
   - The key is saved in your browser's local storage for future use

## 📖 How to Use

### 1. **Upload Your Image**

- Click the file upload button and select an image (JPG, PNG, etc.)
- Your image will appear as **V1** (original version)

### 2. **Create Your Edit Prompt**

- **Manual Entry**: Type your editing instructions in the text area
  - Example: "Change the background to a futuristic city at sunset"
- **Use Suggestions**: Click preset buttons for common edits
- **AI Enhancement**: Click the ⚙️ icon to enhance your prompt with AI

### 3. **Generate Your Edit**

- Click "Apply AI Edit" to process your image
- Wait for the AI to generate your edit (usually 10-30 seconds)
- Your new edit will appear as **V2**

### 4. **Version Management**

- **Switch Versions**: Click V1, V2, V3 buttons to view different versions
- **Continue Editing**: Select any version and click "Continue from VX" to edit further
- **Download**: Click "Download VX" to save the currently selected version

### 5. **Iterative Editing**

- You can create unlimited versions by continuing to edit
- Each edit creates a new version (V1 → V2 → V3 → V4...)
- Go back to any previous version to branch your editing workflow

## 🎯 Best Practices

### 📝 Writing Effective Prompts

**✅ Good Prompts:**

- "Change the person's hair to vibrant blue with purple highlights"
- "Replace the background with a serene mountain landscape at golden hour"
- "Add a stylish black leather jacket to the person"
- "Transform the image into a watercolor painting style"
- "Make the sky dramatic with storm clouds and lightning"

**❌ Avoid These:**

- Vague descriptions: "make it better"
- Impossible requests: "add a person who isn't there"
- Contradictory instructions: "make it darker and brighter"

### 🎨 Editing Strategies

1. **Start Simple**: Begin with basic changes before complex transformations
2. **Use Specific Details**: Include colors, styles, lighting preferences
3. **Iterate Gradually**: Make incremental changes rather than dramatic overhauls
4. **Experiment with Styles**: Try artistic filters, painting styles, or mood changes
5. **Save Favorites**: Download versions you like before continuing

### 🔄 Version Management Tips

- **Keep V1 Safe**: Always preserve your original image
- **Branch Strategically**: Go back to earlier versions to try different directions
- **Use Descriptive Prompts**: This helps when reviewing version tooltips later
- **Download Regularly**: Save versions you're happy with

### ⚡ Performance Tips

- **Image Size**: Larger images take longer to process
- **Prompt Length**: Detailed prompts work better than very short ones
- **Internet Speed**: Ensure stable connection for best results
- **Retry if Needed**: If generation fails, try again - AI results can vary

## 🎨 Example Editing Workflows

### Portrait Enhancement

1. **V1**: Upload portrait photo
2. **V2**: "Enhance lighting and add professional studio lighting"
3. **V3**: "Add a subtle blur to the background"
4. **V4**: "Adjust colors to be warmer and more vibrant"

### Creative Transformation

1. **V1**: Upload landscape photo
2. **V2**: "Transform into an anime art style"
3. **V3**: "Add cherry blossoms falling in the scene"
4. **V4**: "Make the sky a beautiful sunset with pink and orange colors"

### Background Replacement

1. **V1**: Upload person photo
2. **V2**: "Remove background and replace with a modern office"
3. **V3**: Go back to V1, try "Replace background with a tropical beach"
4. **V4**: From V3, "Add palm trees and make the water more turquoise"

## 🔧 Troubleshooting

### Common Issues

**❌ "Please set your API key first"**

- Solution: Click the key icon (🔑) and enter your Google AI API key

**❌ "Failed to generate image"**

- Check your internet connection
- Verify your API key is correct
- Try a simpler prompt
- Wait a moment and retry

**❌ "No image data found in API response"**

- The prompt might be too complex or unclear
- Try rephrasing your request
- Ensure the prompt is appropriate for image editing

**❌ Slow generation times**

- Large images take longer to process
- Complex prompts require more processing time
- Check your internet connection speed

### API Limits

- Google AI has usage limits and quotas
- If you exceed limits, wait before trying again
- Consider upgrading your Google AI plan for higher limits

## 🛡️ Privacy & Security

- **Local Processing**: Your API key is stored only in your browser
- **No Server**: Images are processed directly with Google AI
- **Privacy**: Your images are not stored on any third-party servers
- **Secure**: All communications use HTTPS encryption

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **Google AI**: For providing the powerful Gemini AI model
- **Tailwind CSS**: For the beautiful and responsive styling
- **Community**: For feedback and suggestions

## 📞 Support

If you encounter any issues or have questions:

1. Check the troubleshooting section above
2. Review the [Google AI documentation](https://ai.google.dev/)
3. Open an issue on GitHub
4. Contact the project maintainers

---

**Happy Editing! 🎨✨**

Transform your images with the power of AI and create stunning visual content with just a few words.
