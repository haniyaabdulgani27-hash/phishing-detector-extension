
# 🛡️ Phishing Detector Browser Extension

A lightweight Chrome browser extension that analyzes the URL of the currently active webpage and identifies patterns commonly associated with suspicious or phishing URLs.

The project uses a **rule-based heuristic detection approach** to calculate a risk score and explain which suspicious indicators were detected.

This project was developed as a cybersecurity learning project to understand URL analysis, browser extension development, and basic phishing detection techniques.

## 🚀 Features

- Analyzes the URL of the currently active browser tab.
- Detects IP addresses used instead of domain names.
- Identifies unusually long URLs.
- Detects suspicious keywords such as `login`, `verify`, `password`, and `bank`.
- Checks whether a website uses HTTPS.
- Detects the presence of `@` symbols in URLs.
- Identifies hostnames with unusually many subdomains.
- Detects multiple URL-encoded characters.
- Calculates a risk score based on detected indicators.
- Displays the reasons behind the risk score.
- Classifies URLs into three risk levels:
  - 🟢 Low Risk
  - 🟡 Suspicious
  - 🔴 High Risk

## ⚙️ How It Works

The extension follows a simple URL-analysis workflow:

```text
User opens a webpage
        ↓
Clicks the browser extension
        ↓
Extracts the active tab URL
        ↓
Analyzes URL characteristics
        ↓
Checks suspicious indicators
        ↓
Calculates risk score
        ↓
Determines risk classification
        ↓
Displays result and detection reasons
```

## 🔍 Detection Rules

The extension currently uses seven heuristic rules.

| Indicator | Risk Score |
|---|---:|
| IP address used as hostname | +25 |
| URL length greater than 100 characters | +10 |
| Suspicious keyword detected | +10 |
| Website not using HTTPS | +10 |
| `@` symbol found in URL | +20 |
| More than four hostname components | +10 |
| Five or more encoded character sequences | +10 |

### Risk Classification

| Score | Classification |
|---|---|
| 0–30 | 🟢 Low Risk |
| 31–60 | 🟡 Suspicious |
| 61+ | 🔴 High Risk |

**Note:** These scores are manually assigned heuristic weights. They do not represent the actual probability that a website is malicious.

## 🧪 Testing

The extension was tested using safe URL patterns representing different scenarios:

- Normal HTTPS URLs
- HTTP URLs
- URLs containing suspicious keywords
- IP-address-based URLs
- URLs containing `@` symbols
- URLs with multiple subdomains
- Unusually long URLs
- URLs containing encoded characters

Testing focused on checking whether the configured rules correctly identified the selected URL patterns. Real phishing websites were not intentionally visited.

## 💻 Installation

1. Clone or download this repository.
2. Open Google Chrome.
3. Navigate to `chrome://extensions`.
4. Enable **Developer mode**.
5. Click **Load unpacked**.
6. Select the `phising detector` folder containing `manifest.json`.
7. Open a webpage.
8. Click the Phishing Detector extension.
9. Click **Check Website** to analyze the current URL.

## ⚠️ Limitations

Although the extension can identify some suspicious URL patterns, it has several limitations:

### 1. Rule-Based Detection Only
The extension relies on predefined URL patterns and manually assigned risk scores. It does not use machine learning or advanced phishing detection algorithms.

### 2. False Positives
Legitimate websites may contain suspicious-looking characteristics, such as long URLs, security-related keywords, encoded characters, or multiple subdomains. These may incorrectly increase the risk score.

### 3. False Negatives
Some phishing websites use clean-looking URLs that do not trigger any of the configured rules. Such websites may receive a Low Risk classification even when they are malicious.

### 4. No Threat Intelligence Integration
The current implementation does not connect to external threat intelligence services, malicious URL databases, or domain reputation APIs.

### 5. No Webpage Content Analysis
The extension analyzes URL characteristics only. It does not inspect webpage HTML, login forms, JavaScript behaviour, page content, or other elements that could indicate phishing activity.

### 6. No Redirect Analysis
The extension does not follow redirect chains or verify whether the final destination differs from the original URL.

### 7. Manual Scanning
The extension performs analysis only when the user opens it and clicks the **Check Website** button. It does not continuously monitor webpages in the background.

### 8. Simplified URL Validation
The current implementation uses basic string and hostname checks. For example, its IPv4 pattern does not validate whether each IP address segment is within the valid numerical range.

### Important Security Note

A Low Risk result does not guarantee that a website is safe, and a High Risk result does not automatically prove that it is malicious.

The risk score should be treated as an initial warning indicator, not a definitive security verdict. Users should independently verify suspicious websites before entering credentials or sensitive information.

## 🔮 Future Improvements

Possible improvements to make the project more effective include:

- Integration with threat intelligence APIs.
- Domain reputation checking.
- Machine-learning-based URL classification.
- Improved URL parsing and validation.
- Redirect-chain analysis.
- Better legitimate-domain recognition.
- Improved false-positive and false-negative handling.
- Automatic background URL scanning.
- More detailed security reports.
- Improved user interface and visualization.
- Testing with labelled phishing and legitimate URL datasets.

## 🛠️ Technologies Used

- HTML
- CSS
- JavaScript
- Chrome Extension APIs
- Chrome Extension Manifest V3
- Git and GitHub

## 🎯 Project Objective

The objective of this project was to understand how browser extensions can access webpage URLs, apply basic security heuristics, and identify potentially suspicious URL characteristics.

Through this project, I explored basic phishing indicators, URL analysis, risk scoring, and browser extension development.

**Project Type:** Cybersecurity Learning & Portfolio Project

**Current Status:** Basic rule-based URL analysis prototype.
