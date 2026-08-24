# 📰 Digital News Dashboard

A modern and responsive **Digital News Dashboard** that displays the latest global news using the **NewsAPI**. The project provides a clean, interactive interface where users can search for news and open complete articles from their original sources.

## 🚀 Live Demo

🔗 **Live Website:**
  https://pratthima.github.io/Newspaper-Dashboard/

## 📌 Project Overview

The Digital News Dashboard is a frontend web application designed to provide users with quick access to current news articles.

The application automatically loads the latest news when opened and allows users to search for specific topics using the search bar.

## ✨ Features

* 📰 Display latest global news
* 🔍 Search news by keyword
* 🌐 Real-time news data using NewsAPI
* 📱 Responsive design
* 🎨 Modern glassmorphism-style news cards
* ✨ Animated digital grid background
* 🖼️ News article images
* 📖 "Read More" links for complete articles
* ⏳ Loading message while fetching news
* ⚠️ Error handling when news cannot be retrieved
* ⌨️ Press **Enter** to search
* 📊 Displays up to 12 news articles

## 🛠️ Technologies Used

| Technology      | Purpose                            |
| --------------- | ---------------------------------- |
| HTML5           | Structure of the website           |
| CSS3            | Styling and animations             |
| Bootstrap 5.3.2 | Responsive UI and layout           |
| JavaScript      | Application logic and API requests |
| NewsAPI         | Fetching real-time news            |
| Google Fonts    | Poppins typography                 |

Bootstrap 5.3.2 and the Poppins font are used in the project.

## 🎨 UI Design

The dashboard uses a modern dark interface with:

* Gradient background
* Animated grid effect
* Glass-style news cards
* Rounded search bar
* Hover animations
* Cyan/blue accent effects
* Responsive Bootstrap layout

The project defines the animated digital grid and card hover effects in its CSS.

## 🔄 How It Works

1. The webpage loads.
2. JavaScript calls the NewsAPI.
3. The latest articles are retrieved.
4. News cards are dynamically generated.
5. Each card displays:

   * News image
   * Article title
   * Description
   * Read More button
6. Users can enter a keyword in the search box.
7. The application fetches news related to that keyword.

The project uses JavaScript's `fetch()` function to request articles from NewsAPI and displays the first 12 results.

## 🔍 Search Functionality

Users can search for specific topics such as:

```text
Technology
AI
Sports
Business
Politics
Science
Education
```

The search button triggers a new API request using the entered keyword. Pressing **Enter** also performs the search.

## 📂 Project Structure

```text
Digital-News-Dashboard/
│
├── index.html
└── README.md
```

## ▶️ How to Run Locally

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Open the project folder

```bash
cd Digital-News-Dashboard
```

### 3. Run the project

Simply open:

```text
index.html
```

in your web browser.

You can also use **VS Code + Live Server** for a better development experience.

## 🔑 API Configuration

This project uses **NewsAPI** to retrieve news articles.

The API request follows this structure:

```text
https://newsapi.org/v2/everything
```

The application sends parameters for:

* Search query
* Publication date sorting
* English language
* API key

### ⚠️ Security Note

For a public GitHub repository, **do not expose your NewsAPI key directly in `index.html`**.

Instead, store the API key securely using a backend/server-side environment variable or another secure approach.

## 📸 Screenshots

Add screenshots of your project here:

```text
screenshots/
└── dashboard.png
```

Then add:

```markdown
![Digital News Dashboard](screenshots/dashboard.png)
```

## 🌟 Future Improvements

* 🌙 Light/Dark mode
* ⭐ Save favorite articles
* 📂 News categories
* 🕒 Sort news by date
* 🌍 Country-based news
* 📱 Improved mobile interface
* 🔐 Secure backend API integration
* 🧠 AI-powered news summarization
* 🔔 Breaking-news notifications
* 🗄️ User authentication and saved preferences

