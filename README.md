# 📊 Sales Analytics Dashboard

An interactive sales analytics dashboard built with **Streamlit** and **Plotly**. This application provides real-time insights into supermarket sales performance with dynamic filtering capabilities and comprehensive visualizations.

## 🌐 Live Demo

**[View Live Dashboard](https://ayekor-sales.onrender.com/)** ⚡

Click the link above to access the deployed application instantly in your browser.

## ✨ Features

- **Interactive Filters**: Filter data by city, customer type, and gender in real-time
- **Key Performance Indicators (KPIs)**: Display total sales, average ratings, and average transaction values
- **Sales Distribution**: Visualize hourly sales patterns with an interactive area chart
- **Product Analysis**: See sales performance across different product lines
- **Customer Insights**: Analyze sales by gender and customer type
- **Responsive Design**: Beautiful, professional UI with gradient cards and smooth interactions
- **Error Handling**: Gracefully handles empty datasets and missing data

## 🚀 Quick Start

### Prerequisites

- Python 3.7 or higher
- pip (Python package manager)

### Installation

1. **Clone or download the project**
   ```bash
   cd simple-streamlit-app
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the application**
   ```bash
   streamlit run stream_app.py
   ```

4. **Open in browser**
   - The app will automatically open at `http://localhost:8501`
   - If not, manually navigate to that URL in your browser

## 📋 Requirements

| Package | Version |
|---------|---------|
| pandas | 1.3.5 |
| plotly | 5.15.0 |
| streamlit | 1.23.1 |
| openpyxl | 3.8.1 |

## 🎨 Dashboard Layout

### Sidebar Filters
- **📍 Select Cities**: Choose one or more cities from the dataset
- **👥 Select Customer Type**: Filter by Member or Normal customers
- **⚧ Select Gender**: Filter by customer gender

### Main Content Areas

#### 1. **Key Performance Indicators**
   - Total Sales (GHS)
   - Average Customer Rating (with star display)
   - Average Sales Per Transaction
   - Total Transaction Count

#### 2. **Sales Analysis**
   - **Sales by Hour**: Area chart showing hourly sales distribution
   - **Sales by Product Line**: Horizontal bar chart with color gradients

#### 3. **Additional Insights**
   - **Sales by Gender**: Comparative sales analysis
   - **Sales by Customer Type**: Member vs Normal customer performance

## 📁 Project Structure

```
simple-streamlit-app/
├── stream_app.py          # Main Streamlit application
├── requirements.txt       # Python dependencies
├── supermarkt_sales.xlsx  # Dataset (required)
└── README.md             # Documentation
```

## 📊 Data Source

The dashboard expects a file named `supermarkt_sales.xlsx` with the following structure:

- **Required Columns**: City, Customer_type, Gender, Total, Rating, Time, Product line
- **Data Range**: Sheet named "Sales" starting from row 4
- **Format**: Excel workbook with openpyxl compatible format

## 🛠️ Technologies Used

- **Streamlit**: Fast web app framework for data visualization
- **Plotly**: Interactive charting library
- **Pandas**: Data manipulation and analysis
- **OpenPyXL**: Excel file handling

## 💡 How to Use

1. **Load Data**: Ensure `supermarkt_sales.xlsx` is in the project directory
2. **Apply Filters**: Use the sidebar to select desired filters
   - Multi-select enabled on all filters
   - Default shows all data when opened
3. **View Analytics**: Charts update automatically based on selected filters
4. **Export Data**: Right-click on charts to download as PNG

## 🎯 Key Features Explained

### Dynamic Filtering
- All three filters work together with AND logic
- No data message appears when filters result in zero records
- Selecting nothing automatically resets to show all data

### Professional Styling
- Custom gradient KPI cards
- Responsive two-column layout for charts
- Clean typography and color scheme
- Hidden Streamlit footer and menu for professional appearance

### Interactive Visualizations
- Hover tooltips showing exact values
- Color-coded product lines
- Unified hover across hourly sales
- Fully responsive and mobile-friendly

## 📈 Performance

- **Caching**: Data is cached using `@st.cache_data` for optimal performance
- **Hour Column**: Automatically computed from time data on load
- **Responsive Updates**: Filters update visualizations in real-time

## 🐛 Troubleshooting

**Error: "File not found: supermarkt_sales.xlsx"**
- Ensure the Excel file is in the same directory as `stream_app.py`

**Error: "No data available for selected filters"**
- This is expected when filters don't match any records
- Adjust filter selections to see data

**Port already in use (port 8501)**
```bash
streamlit run stream_app.py --server.port 8502
```

## 📝 License

This project is part of a portfolio. Feel free to use and modify for your own projects.

## 🤝 Contributing

To improve this dashboard:
1. Fork the project
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## 📞 Support

For issues or questions, please check the [Streamlit Documentation](https://docs.streamlit.io) or [Plotly Documentation](https://plotly.com/python/).

---

**Built with ❤️ using Streamlit & Plotly**
