# LLM APIs WordPress Plugin Component

A collection of LLM (Large Language Model) API integration classes for WordPress plugins. Provides unified integration with multiple LLM providers including OpenAI, Google Gemini, and xAI Grok. Designed to be integrated into WordPress plugins that follow the [WP Plugin Boilerplate](https://github.com/d5b94396feba3/WP-Plugin-Boilerplate) structure.

## 📦 What This Is

This repository contains **only the LLM API integration classes** - it is **not a complete WordPress plugin**. These classes are designed to be integrated into a parent WordPress plugin that uses the WP Plugin Boilerplate structure.

## 🚀 Features

- **Multi-LLM Support**: Integrate with OpenAI, Google Gemini, and xAI Grok APIs
- **File Attachment Support**: Upload and process PDFs, images, and text files as knowledge bases
- **Conversation History**: Maintain context across multiple interactions
- **Multimodal Support**: Handle both text and image inputs
- **WordPress Standards**: Built following WordPress coding standards and best practices
- **Object-Oriented Architecture**: Clean, maintainable code structure
- **Security Ready**: Built-in security measures and data sanitization

## 📁 Component Structure

This repository contains only the LLM classes. When integrated into a complete WordPress plugin following the [WP Plugin Boilerplate](https://github.com/d5b94396feba3/WP-Plugin-Boilerplate) structure, these files should be placed as follows:

```
your-wp-plugin/
├── 📄 your-plugin.php                 # Main plugin file
├── 📄 index.php
├── 📁 includes/                        # Core PHP classes
│   ├── 📄 index.php
│   ├── 📄 class-main.php               # Plugin orchestrator
│   ├── 📄 class-loader.php             # Hook manager
│   ├── 📄 class-activator.php         # Activation handler
│   ├── 📄 class-deactivator.php        # Deactivation handler
│   └── 📁 llm/                         # ← LLM API integration classes (THIS REPO)
│       ├── 📄 class-llm-openai-completion.php    # OpenAI API handler
│       ├── 📄 class-llm-openai-response.php      # OpenAI response parser
│       ├── 📄 class-llm-openai-manual-parser.php # OpenAI manual parser
│       ├── 📄 class-llm-gemini.php               # Google Gemini API handler
│       ├── 📄 class-llm-grok.php                 # xAI Grok API handler
│       └── 📄 class-llm-grok-manual-parser.php   # Grok manual parser
├── 📁 admin/                           # Backend functionality
│   ├── 📄 index.php
│   ├── 📄 class-admin.php              # Admin controller
│   └── 📁 partials/                    # Admin HTML templates
│       ├── 📄 index.php
│       └── 📄 admin-settings.php
├── 📁 public/                          # Frontend functionality
│   ├── 📄 index.php
│   └── 📄 class-public.php             # Frontend controller
├── 📁 assets/                          # Static files
│   ├── 📄 index.php
│   ├── 📁 css/
│   ├── 📁 js/
│   └── 📁 images/
├── 📁 languages/                       # Translation files
│   └── 📄 index.php
└── 📄 uninstall.php                    # Cleanup when deleted
```

## 🔧 LLM Classes Overview

### OpenAI Integration (`class-llm-openai-completion.php`)

**Class**: `AICA_Plugin_LLM_OpenAI`

**Methods**:
- `llm_api_v2($system_instruction, $user_query, $history = [])`: Full-featured API call with file attachments and conversation history
- `llm_api_v3($system_instruction, $user_query, $history = [])`: Simplified API call without file attachments

**Features**:
- Supports image attachments (base64 encoded)
- PDF and text file processing
- Conversation history management
- Configurable model and temperature

**WordPress Options**:
- `openai_api_key`: Your OpenAI API key
- `openai_model`: Model name (default: `gpt-4o`)
- `openai_temperature`: Temperature setting (default: `0.7`)

### Google Gemini Integration (`class-llm-gemini.php`)

**Class**: `AICA_Plugin_LLM_Gemini`

**Methods**:
- `llm_api_v2($system_instruction, $user_query, $history = [])`: Full-featured API call with multimodal support
- `llm_api_v3($system_instruction, $user_query, $history = [])`: Simplified API call

**Features**:
- Multimodal content support (text and images)
- Large file handling via Gemini File API
- Automatic file upload for files > 1MB
- PDF and text file extraction
- Safety filtering and error handling

**WordPress Options**:
- `gemini_api_key`: Your Google Gemini API key
- `gemini_model`: Model name (default: `gemini-2.5-flash`)
- `gemini_temperature`: Temperature setting (default: `0.7`)

### xAI Grok Integration (`class-llm-grok.php`)

**Class**: `AICA_Plugin_LLM_Grok`

**Methods**:
- `llm_api_v2($system_instruction, $user_query, $history = [])`: Full-featured API call with file attachments
- `llm_api_v3($system_instruction, $user_query, $history = [])`: Simplified API call with history

**Features**:
- Image and file attachment support
- Large file handling via Grok File API
- PDF and text file processing
- Conversation history support
- File ID caching via transients

**WordPress Options**:
- `grok_api_key`: Your xAI Grok API key
- `grok_model`: Model name (default: `grok-2-1212`)
- `grok_temperature`: Temperature setting (default: `0.7`)

## 📋 Common Features Across All LLM Classes

### File Attachment Support

All LLM classes support knowledge base files stored in WordPress option `ai_agent_knowledge_file_id`:

- **Images**: Base64 encoded and included in API requests
- **PDFs**: Text extracted using PDF parser (for files < 1MB) or uploaded to provider's file API
- **Text Files**: Direct content inclusion or file API upload for large files

### Conversation History

All classes support conversation history in the format:
```php
$history = [
    ['role' => 'user', 'content' => 'User message'],
    ['role' => 'assistant', 'content' => 'AI response'],
    // ... more messages
];
```

### Error Handling

All classes return descriptive error messages for:
- Missing API keys
- API connection errors
- API response errors
- File processing errors

## 🔌 Integration Guide

### Step 1: Copy LLM Classes to Your Plugin

Copy the `includes/llm/` directory from this repository into your WordPress plugin's `includes/` directory:

```bash
# From your plugin root directory
cp -r llms-apis-wp-boilerplate-plugin/includes/llm includes/
```

### Step 2: Include the Classes

In your plugin's main class or loader, include the LLM classes:

```php
// In includes/class-main.php or similar
require_once plugin_dir_path( __FILE__ ) . 'llm/class-llm-openai-completion.php';
require_once plugin_dir_path( __FILE__ ) . 'llm/class-llm-gemini.php';
require_once plugin_dir_path( __FILE__ ) . 'llm/class-llm-grok.php';
```

Or use an autoloader if your plugin has one.

### Step 3: Initialize and Use

```php
// Get your plugin slug (usually defined as a constant)
$plugin_slug = MY_PLUGIN_SLUG; // or 'your-plugin-slug'

// Initialize the LLM class
$openai = new AICA_Plugin_LLM_OpenAI($plugin_slug);

// Use it
$response = $openai->llm_api_v3(
    'You are a helpful assistant.',
    'What is WordPress?'
);
```

## ⚙️ Configuration

### Setting API Keys

Configure API keys via WordPress options (typically through admin settings in your parent plugin):

```php
// OpenAI
update_option('openai_api_key', 'your-openai-api-key');
update_option('openai_model', 'gpt-4o');
update_option('openai_temperature', '0.7');

// Gemini
update_option('gemini_api_key', 'your-gemini-api-key');
update_option('gemini_model', 'gemini-2.5-flash');
update_option('gemini_temperature', '0.7');

// Grok
update_option('grok_api_key', 'your-grok-api-key');
update_option('grok_model', 'grok-2-1212');
update_option('grok_temperature', '0.7');
```

### Setting Knowledge Base File

```php
// Set a WordPress attachment ID as the knowledge base
update_option('ai_agent_knowledge_file_id', $attachment_id);
```

## 💻 Usage Examples

### Using OpenAI

```php
$openai = new AICA_Plugin_LLM_OpenAI('your-plugin-slug');

// Simple call
$response = $openai->llm_api_v3(
    'You are a helpful assistant.',
    'What is WordPress?'
);

// With history and file attachments
$history = [
    ['role' => 'user', 'content' => 'Hello'],
    ['role' => 'assistant', 'content' => 'Hi! How can I help?']
];

$response = $openai->llm_api_v2(
    'You are a helpful assistant.',
    'Tell me about the attached file.',
    $history
);
```

### Using Gemini

```php
$gemini = new AICA_Plugin_LLM_Gemini('your-plugin-slug');

$response = $gemini->llm_api_v2(
    'You are a helpful assistant.',
    'Analyze this image.',
    []
);
```

### Using Grok

```php
$grok = new AICA_Plugin_LLM_Grok('your-plugin-slug');

$response = $grok->llm_api_v2(
    'You are a helpful assistant.',
    'What can you tell me?',
    []
);
```

## 🔒 Security Features

- Direct file access protection via `defined( 'ABSPATH' ) || exit;`
- WordPress nonce verification (when used in admin forms)
- Proper capability checks (implement in parent plugin)
- Data sanitization and validation
- Prepared database statements
- Escaped output

## 📝 Dependencies

- **WordPress**: 5.0 or higher
- **PHP**: 7.4 or higher
- **PDF Parser**: Uses `AICA_Plugin_Smalot_Parser` class (must be included separately in parent plugin)

## 🔄 Development

### Adding New LLM Providers

To add a new LLM provider:

1. Create a new class file in `includes/llm/` following the naming convention: `class-llm-{provider}.php`
2. Implement the standard methods:
   - `llm_api_v2($system_instruction, $user_query, $history = [])`
   - `llm_api_v3($system_instruction, $user_query, $history = [])`
3. Follow the same pattern for file attachments and error handling
4. Use the `AICA_Plugin_` prefix for class names (or adapt to your plugin's prefix)

### File Structure Notes

- All classes use the `AICA_Plugin_` prefix (you may need to adapt this to your plugin's naming convention)
- All LLM classes require a `$plugin_slug` parameter in the constructor
- File attachments are handled via WordPress option `ai_agent_knowledge_file_id`
- Large files (>1MB) are automatically uploaded to provider's file API when supported
- PDF parsing requires the `AICA_Plugin_Smalot_Parser` class to be available

## 📄 License

This project is licensed under the GPL-2.0+ License - see the [GPL v2 license](http://www.gnu.org/licenses/gpl-2.0.txt) for details.

## 🙏 Credits

- Designed for use with [WP Plugin Boilerplate](https://github.com/d5b94396feba3/WP-Plugin-Boilerplate)
- Follows WordPress coding standards and best practices

## 📚 Additional Resources

- [WordPress Plugin Handbook](https://developer.wordpress.org/plugins/)
- [OpenAI API Documentation](https://platform.openai.com/docs)
- [Google Gemini API Documentation](https://ai.google.dev/docs)
- [xAI Grok API Documentation](https://docs.x.ai/)
