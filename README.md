# <center> 🎵 Music Map Dashboard
## Interactive Global Music Analytics Platform

**🌐 Live Dashboard:** [https://maxpopper.github.io/Music_Map_Dashboard/](https://maxpopper.github.io/Music_Map_Dashboard/)

---

## 📊 Business Problem

Music labels, artists, and marketing teams need **data-driven insights** to understand regional engagement patterns and identify growth opportunities across global markets. This interactive dashboard provides **real-time analytics** on top-performing artists across 5 global regions, enabling strategic decisions about:
- Tour routing and venue selection
- Marketing spend allocation by region
- Market expansion opportunities
- Competitive benchmarking

---

## 🚀 Project Summary

Built an **interactive geospatial web dashboard** using **YouTube Data API v3**, **Python**, and **Leaflet.js** to visualize music engagement patterns across 5 global regions. The dashboard analyzes **20 top-performing artists** (4 per region) with real-time subscriber and view count data, enabling users to explore regional trends and artist performance through an intuitive map interface.

**Key Features:**
- Interactive map with clickable regional overlays
- Real-time artist metrics (subscribers, views, video count)
- Visual comparison across 5 global music markets
- Responsive design accessible on desktop and mobile

![Overall Map View](images/Overall_map.png)
*Interactive map showing 5 global regions with top artists*

![Artist Metrics Example](images/Badbunny_Map.png)
*Detailed artist metrics displayed on click (example: Bad Bunny)*

---

## 🛠️ Technologies Used

- **Data Collection:**  YouTube Data API v3
- **Languages:**        Python, JavaScript, HTML/CSS
- **Python Libraries:** googleapiclient, pandas, datetime
- **Visualization:**    Leaflet.js (interactive mapping)
- **Data Processing:**  Jupyter Notebook for ETL workflow
- **Deployment:**       GitHub Pages (static site hosting)
- **Version Control:**  Git/GitHub

---

## 📈 Artists Analyzed (20 Total Across 5 Regions)

### 🇺🇸 **US/Canada** (4 Artists)
- **Taylor Swift** - 57M subscribers, 33.7B total views, 226 videos
- **The Weeknd** - 34.7M subscribers, 26.3B views, 172 videos
- **Drake** - 29.4M subscribers, 17.3B views, 62 videos
- **Beyoncé** - 26.8M subscribers, 18.4B views, 252 videos

### 🌎 **Latin America** (4 Artists)
- **Bad Bunny** - 47.6M subscribers, 34.0B views, 155 videos
- **Karol G** - 36M subscribers, 22.9B views, 161 videos
- **Feid** - 5.89M subscribers, 6.79B views, 129 videos
- **Peso Pluma** - 5.47M subscribers, 3.71B views, 140 videos

### 🌍 **Africa** (4 Artists)
- **Burna Boy** - 4.69M subscribers, 2.69B views, 253 videos
- **Rema** - 4.04M subscribers, 1.55B views, 128 videos
- **WizKid** - 3M subscribers, 1.91B views, 65 videos
- **Tyla** - 1.52M subscribers, 447M views, 144 videos

### 🇰🇷 **South Korea** (4 Artists)
- **BLACKPINK** - 93.2M subscribers, 35.3B views, 594 videos (highest subscriber count globally)
- **BTS** - 77.6M subscribers, 22.5B views, 2,470 videos
- **TWICE** - 17M subscribers, 5.96B views, 1,475 videos
- **EXO** - 9.63M subscribers, 1.23B views, 492 videos

### 🇬🇧 **UK** (4 Artists)
- **Ed Sheeran** - 54.3M subscribers, 31.8B views, 463 videos
- **Adele** - 31.1M subscribers, 15.3B views, 15 videos
- **Dua Lipa** - 23.2M subscribers, 12.7B views, 215 videos
- **Harry Styles** - 14.7M subscribers, 6.34B views, 17 videos

---

## 📊 Key Findings

### 🏆 **Top Performers by Metric**

**By Subscribers:**
1. **BLACKPINK** (South Korea) - 93.2M
2. **BTS** (South Korea) - 77.6M
3. **Taylor Swift** (US/Canada) - 57M
4. **Ed Sheeran** (UK) - 54.3M
5. **Bad Bunny** (Latin America) - 47.6M

**By Total Views:**
1. **BLACKPINK** (South Korea) - 35.3B views
2. **Bad Bunny** (Latin America) - 34.0B views
3. **Taylor Swift** (US/Canada) - 33.7B views
4. **Ed Sheeran** (UK) - 31.8B views
5. **The Weeknd** (US/Canada) - 26.3B views

**By Average Views per Video (Engagement Efficiency):**
1. **Adele** (UK) - 1.02B views/video (15 videos total)
2. **Harry Styles** (UK) - 373M views/video (17 videos)
3. **Drake** (US/Canada) - 280M views/video (62 videos)
4. **Bad Bunny** (Latin America) - 219M views/video (155 videos)
5. **The Weeknd** (US/Canada) - 153M views/video (172 videos)

### 🌍 **Regional Insights**

**South Korea: Highest Subscriber Concentration**
- Commands 2 of the top 3 spots globally (BLACKPINK #1 at 93.2M, BTS #2 at 77.6M)
- BLACKPINK leads ALL artists globally with 35.3B total views
- K-Pop demonstrates exceptional global reach despite regional origins
- Average: 49.4M subscribers per artist (highest of all regions)

**US/Canada: Consistent High Performance**
- Taylor Swift remains top Western artist with 57M subscribers and 33.7B views
- Four artists all exceed 26M subscribers (most consistent region)
- The Weeknd shows strong growth at 34.7M subscribers
- Average: 37M subscribers per artist

**Latin America: Explosive Growth Trajectory**
- Bad Bunny ranks #5 globally (47.6M subscribers, 34.0B views)
- Karol G demonstrates strong female representation (36M subscribers)
- Peso Pluma shows rapid rise with 5.47M subscribers despite recent channel creation (2023)
- Region shows highest content production rate (155-161 videos for top artists)

**UK: High Engagement Efficiency**
- Adele and Harry Styles show highest views-per-video ratios globally (1B+ and 373M respectively)
- Ed Sheeran ranks #4 globally with 54.3M subscribers
- Quality-over-quantity approach: Adele has only 15 videos but 15.3B total views
- Dua Lipa represents strong emerging UK artist presence (23.2M subscribers)

**Africa: Emerging Market with Strong Regional Leaders**
- Burna Boy leads regional presence (4.69M subscribers, 2.69B views)
- Tyla represents breakout new artist (1.52M, 447M views)
- Fastest-growing regional market with increasing global recognition
- Opportunity for significant subscriber growth and market expansion

### 💡 **Strategic Takeaways**

- **K-Pop dominance:** South Korean artists command the highest subscriber counts globally, demonstrating exceptional international fan loyalty
- **Engagement efficiency matters:** UK artists (Adele, Harry Styles) achieve massive view counts with minimal video output, showing quality content strategy
- **Latin America rising:** Bad Bunny's 34B views rival established global superstars, indicating rapid market growth and expansion potential
- **US/Canada stability:** Consistent high performance across all four artists shows market maturity and reliability
- **Africa's potential:** Lower current subscriber counts represent untapped growth opportunity as global music consumption diversifies

---

## 🚀 How to Use This Dashboard

### **Option 1: Explore the Live Dashboard** (Recommended - No Setup Required)

**Visit:** [https://maxpopper.github.io/Music_Map_Dashboard/](https://maxpopper.github.io/Music_Map_Dashboard/)

**How to Interact:**
1. **View Global Overview:** See all 5 regions highlighted on the world map
2. **Click a Region:** Click any colored region to zoom in and reveal artist markers
3. **View Artist Metrics:** Click an artist marker to see:
   - Artist profile image
   - Subscriber count
   - Total view count
   - Number of videos
4. **Zoom Out:** Click the same marker again to return to global view
5. **Explore:** Navigate between regions to compare artists

---

### **Option 2: Run Locally & Update Data** (For Developers)

#### **Prerequisites**

```bash
# Install required Python packages
pip install --upgrade google-api-python-client
pip install pandas
```

#### **YouTube API Setup**

1. **Get API Key:**
   - Register at [Google Cloud Console](https://console.cloud.google.com/)
   - Navigate to **Dashboard** → **Create Project**
   - Go to **Library** → Activate **YouTube Data API v3**
   - Go to **Credentials** → **Create Credential** → **API Key**
   - Save your API key securely

2. **Find Artist Channel IDs:**
   - Visit artist's YouTube channel
   - Click `>` button (below channel name) or right of profile picture
   - Select **Share Channel** → **Copy channel ID**

#### **Running the Project**

```bash
# 1. Clone repository
git clone https://github.com/davidcastanoe/Music_Map_Dashboard.git
cd Music_Map_Dashboard

# 2. Open Jupyter Notebook
jupyter notebook "Api_mixed.ipynb"

# 3. In the notebook:
- Import API: from googleapiclient.discovery import build
- Replace api_key='xxxxx' with your actual API key
- Channel IDs are already configured for all 20 artists
- Run all cells to collect updated data

# 4. Export data to JavaScript
- Python outputs are structured as dictionaries
- Copy artist data arrays (LA_data, African_data, us_can_data, korea_data, uk_data)
- Paste into logic.js file for visualization

# 5. Open index.html in browser to view dashboard locally
```

![API Setup Example](images/API,%20Channel%20ID.png)
*Example of API key and Channel ID configuration in Jupyter Notebook*

---

## 📂 Project Structure

```
Music_Map_Dashboard/
├── index.html                      # Main dashboard page
├── style.css                       # Dashboard styling
├── logic.js                        # Leaflet.js map logic & artist data
├── Api_mixed.ipynb                 # Python notebook for YouTube API data collection
├── images/
│   ├── Overall_map.png             # Dashboard screenshots
│   ├── Badbunny_Map.png
│   ├── API, Channel ID.png
│   ├── Data Collection Process.png
│   ├── [artist_images].jpg         # Artist profile images for markers
└── README.md
```

---

## 🔁 Data Collection Process

![Data Collection Workflow](images/Data%20Collection%20Process.png)

**Workflow Steps:**
1. **Extract:** Use YouTube Data API v3 to retrieve artist channel statistics:
   - Channel name, country, creation date
   - Subscriber count, video count, total view count
   - Calculated metrics: average views per video, videos per year

2. **Transform:** Process API response data in Python (Jupyter Notebook):
   - Parse JSON responses from YouTube API
   - Format numbers for visualization (e.g., 93,200,000 → "93.2M")
   - Add geographic coordinates for each artist's hometown
   - Organize data by region (5 arrays: LA_data, African_data, us_can_data, korea_data, uk_data)

3. **Load:** Export structured data to JavaScript:
   - Copy Python dictionary outputs
   - Paste into logic.js for Leaflet.js consumption
   - Map artist data to geographic markers

4. **Visualize:** Render interactive map with Leaflet.js:
   - Regional overlays for each of 5 regions
   - Clickable markers for each artist (20 total)
   - Pop-ups displaying metrics and artist images

5. **Deploy:** Host on GitHub Pages for public access

---

## 🎯 Skills Demonstrated

- **API Integration:** Successfully integrated YouTube Data API v3 for real-time data collection across 20 artist channels
- **Data Processing:** Python ETL pipeline to extract, transform, and structure API data (googleapiclient, pandas, datetime)
- **Interactive Visualization:** Built dynamic Leaflet.js map with clickable markers, regional overlays, and zoom functionality
- **Front-End Development:** HTML/CSS/JavaScript for responsive web interface
- **Web Deployment:** Deployed interactive dashboard on GitHub Pages
- **Geospatial Analytics:** Regional data visualization with custom map markers based on artist hometown coordinates
- **UI/UX Design:** Created intuitive user interface for exploring complex music industry data
- **Data Analysis:** Calculated derived metrics (views per video, videos per year, engagement rates)

---

## 💡 Business & Industry Applications

### **For Music Labels:**
- **Market Prioritization:** Identify high-growth markets (Latin America shows 34B views for Bad Bunny, approaching established Western artists)
- **Artist Benchmarking:** Compare signed artists against regional competitors using subscriber and engagement metrics
- **Investment Decisions:** Use views-per-video ratios to identify efficient content creators (Adele: 1B views/video vs. industry average)
- **Tour Planning:** Allocate tour budgets based on regional subscriber density and engagement patterns

### **For Artists & Management:**
- **Geographic Targeting:** Understand where your audience base is strongest to optimize tour routing and promotional spend
- **Growth Opportunities:** Identify emerging markets (Africa shows growth potential with lower current subscriber bases)
- **Content Strategy:** Learn from high-engagement artists (Adele's 15 videos = 15.3B views demonstrates quality-over-quantity approach)
- **Competitive Intelligence:** Track performance against regional peers and global superstars in real-time

### **For Marketing Teams:**
- **Budget Allocation:** Direct marketing spend to regions showing highest engagement (South Korea: 49.4M average subscribers per artist)
- **Influencer Partnerships:** Identify top regional artists for collaboration opportunities (BLACKPINK at 93.2M subscribers offers massive reach)
- **Campaign Performance:** Track real-time metrics to measure impact of marketing initiatives on subscriber/view growth
- **Market Entry Strategy:** Use data to inform expansion into new geographic markets with lower competition

### **For Music Industry Analysts:**
- **Trend Identification:** Track emergence of new genres and regional music movements (K-Pop global dominance, Latin music growth)
- **Market Research:** Quantify regional market sizes and growth trajectories using subscriber and view data
- **Revenue Forecasting:** Model potential streaming revenue based on view counts and engagement rates
- **Industry Reporting:** Generate data-driven insights on global music consumption patterns

---

## 📌 Project Presentation

**Download Full Presentation:** [View PDF](https://github.com/davidcastanoe/Music_Map_Dashboard/blob/main/Presentation%20PDF/Presentation.pdf)

---

## 📊 Data Source & Ethics

**Data Source:** YouTube Data API v3 (public artist channel statistics)

**Ethical Considerations:**
- All data used is publicly available on YouTube.com and accessible to any user
- No private or restricted information accessed
- Artist metrics displayed are identical to what appears on public YouTube channels
- Data collected for educational and analytical purposes only
- Project respects YouTube's Terms of Service and API usage guidelines
- No personally identifiable information (PII) collected or stored

---

## 👥 Project Team

**Columbia Data Analytics & Visualization Bootcamp** — Fall 2024

- **David Castaño** - API Integration, Python Data Processing, Statistical Analysis, Project Coordination
- **Max Popper** - Front-End Development, Leaflet.js Implementation, GitHub Pages Deployment
- **Kimani Phillips** - Regional Data Analysis, UI/UX Design, Visual Design

**Special Thanks:**
edX Tutors, AskBCS Learning Assistants, Columbia Instructors & TAs, ChatGPT (code troubleshooting)

---

## 📫 Contact

**David Castaño**  
📧 David.castanoe@gmail.com  
💼 [LinkedIn](https://linkedin.com/in/davidcastanoe)  
💻 [GitHub: davidcastanoe](https://github.com/davidcastanoe)

**Project Collaborators:**
- Max Popper - [GitHub: maxpopper](https://github.com/maxpopper)
- Kimani Phillips - [GitHub: KimaniPhillips12](https://github.com/KimaniPhillips12)

---

*Questions about this dashboard? Interested in music industry analytics? Feel free to reach out!*

---

## 📚 Additional Resources

- [YouTube Data API Documentation](https://developers.google.com/youtube/v3)
- [Leaflet.js Documentation](https://leafletjs.com/)
- [Google Cloud Console](https://console.cloud.google.com/)
- [GitHub Pages Documentation](https://pages.github.com/)

---

✨ **This project showcases my ability to:**
- Integrate external APIs for real-time data collection
- Build interactive, user-friendly data visualizations
- Process and structure unstructured API data
- Deploy web applications for public access
- Perform comparative regional analysis across global markets
- Calculate derived metrics and engagement rates
- Translate complex data into clear visual insights for business decision-making