# 🛒 Smart Grocery App – NutriAI Pantry Radar

An AI-powered Smart Grocery and Pantry Management Application designed to help users manage grocery inventory, monitor food expiration dates, explore food-waste trends, and discover recipe ideas using available ingredients.

The application combines a React-based dashboard with an AI-powered chatbot to make pantry management easier and smarter.

## ✨ Key Features

### 📦 Smart Pantry Inventory
- Load grocery inventory from a CSV dataset.
- Display grocery item names and categories.
- View product expiration dates.
- Organize pantry information in a simple dashboard.

### 📊 Food Waste Trend Dashboard
- Visualize weekly food-waste trends.
- Explore changes in the displayed waste-rate data.
- Interactive chart visualization using Recharts.

### 🤖 NutriAI Chef – AI Chatbot
- Ask questions about available pantry ingredients.
- Get recipe suggestions based on available ingredients.
- Interact with an AI-powered chef assistant.
- Connect to the OpenAI API through a Netlify serverless function.

## 🖥️ Application Preview

The dashboard includes:
- Pantry inventory overview
- Food-waste trend chart
- AI-powered recipe assistant

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| React | Frontend application |
| Vite | Development and build tool |
| JavaScript | Application logic |
| Tailwind CSS | Styling |
| PapaParse | CSV data processing |
| Recharts | Data visualization |
| Lucide React | Icons |
| OpenAI API | AI chatbot responses |
| Netlify Functions | Serverless backend |
| Node.js | Backend runtime |

## 📂 Project Structure

```text
Smart-Grocery-App/
│
├── data-science/
│   └── notebook.ipynb
│
└── web-app/
    ├── netlify/
    │   └── functions/
    │       └── chat.js
    │
    ├── public/
    │   └── Cleaned_NutriAI_Data.csv
    │
    ├── src/
    │   ├── App.jsx
    │   └── main.jsx
    │
    ├── index.html
    ├── package.json
    ├── vite.config.js
    └── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/asinsanadahami622-svg/Smart-Grocery-App.git
```

### 2. Navigate to the Web App

```bash
cd Smart-Grocery-App/web-app
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure the OpenAI API Key

Create a `.env` file inside the `web-app` folder:

```env
OPENAI_API_KEY=your_openai_api_key
```

Keep your API key private. Never upload your `.env` file to GitHub.

### 5. Run the Application

```bash
npm run dev
```

Open the local URL displayed in your terminal.

### 6. Run the Netlify Function Locally

To test the AI chatbot locally, install the Netlify CLI:

```bash
npm install -g netlify-cli
```

Then run:

```bash
netlify dev
```

Make sure the OpenAI API key is available to the Netlify development environment.

## 🔄 Application Workflow

1. The application loads grocery data from a CSV file.
2. Pantry items and expiration dates are displayed.
3. The dashboard visualizes weekly food-waste trend data.
4. Users enter questions into the NutriAI Chef chatbot.
5. The backend sends the user's question and available pantry ingredients to the OpenAI API.
6. The chatbot displays the generated response.

## 🎯 Project Objectives

- Improve grocery and pantry inventory management.
- Help users keep track of food expiration dates.
- Encourage awareness of food waste.
- Provide recipe suggestions based on available ingredients.
- Explore the integration of AI into everyday applications.

## 🚀 Future Improvements

- Add automatic expiration-date alerts.
- Implement grocery stock management.
- Improve food-waste prediction using machine learning.
- Add personalized meal recommendations.
- Support multiple languages.
- Improve mobile responsiveness.
- Add user authentication and personalized pantry profiles.

## 👩‍💻 Author

**Asinsana Dahami**

IT Undergraduate | Data Science Enthusiast

- GitHub: [@asinsanadahami622-svg](https://github.com/asinsanadahami622-svg)

---

⭐ If you find this project interesting, consider giving the repository a star!
