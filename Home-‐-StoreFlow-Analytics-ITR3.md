# StoreFlow Analytics – Current Iteration

StoreFlow Analytics is a desktop analytics system designed to help retail store owners configure store layouts, connect camera footage to specific stores, and explore customer-flow and sales-related analytics in one local application.

This iteration moves well beyond the earlier foundation-only version. The program now includes store creation, local database-backed data management, merged camera-video setup, aisle and zone configuration, heatmap generation, revenue analytics, basket analytics, simulation playback, and a structured analytics dashboard. It is still a local desktop tool rather than a full production analytics platform, but it now provides a much broader working feature set for setup, visualization, and analysis.

## Features

### Main Application
- Desktop application titled **StoreFlow Analytics**
- Main analytics workspace for setup and visualization
- Bottom log window for runtime messages and system feedback
- Menu bar for data management, view options, and help/support access

![alt](https://github.com/hvpham-yorku/project-group-12-0x5572414e657264/blob/Staging/assets/wikiPics/main.png)
### Menu Bar

#### File
- Settings submenu
- Database wipe option
- Demo-data population options for testing and demonstration

![alt](https://github.com/hvpham-yorku/project-group-12-0x5572414e657264/blob/Staging/assets/wikiPics/file.png)

#### Data
- Create merged camera video file
- Create aisles for store
- Add store
- Import generated sales CSVs

![alt](https://github.com/hvpham-yorku/project-group-12-0x5572414e657264/blob/Staging/assets/wikiPics/data.png)


#### View
- Theme selection:
  - Dark
  - Light
  - Default
  - Retro 

![alt](https://github.com/hvpham-yorku/project-group-12-0x5572414e657264/blob/Staging/assets/wikiPics/view.png)
![alt](https://github.com/hvpham-yorku/project-group-12-0x5572414e657264/blob/Staging/assets/wikiPics/light.png)

#### Help
- Open Wiki/Readme
- Delete orphaned DB videos

![alt](https://github.com/hvpham-yorku/project-group-12-0x5572414e657264/blob/Staging/assets/wikiPics/help.png)

### Store Management
- Add a new store using a popup form
- Save store records locally in the database
- Refresh store selections across related setup windows after creation

### Camera Video Merge Setup
- Import multiple video files
- Choose which videos to include in the merge
- Shift video positions up, down, left, and right for alignment
- Preview the merged layout using blended first-frame images
- Assign the merged result to a selected store
- Save the merged output as a store-linked video record

### Aisle / Zone Setup
- Select a store
- Select a merged video for that store
- Load existing aisle and zone rectangles
- Add and remove zones
- Move zones up, down, left, and right
- Resize zones wider, narrower, taller, and shorter
- Preview zones over the selected video frame
- Save zones back to the database as aisle records

### Data Selection Panel
- Select chart type
- Select start time and end time
- Swap categories and counts
- Choose count/category filters
- Update the chart display based on selected criteria

At the moment, the main visible custom chart type exposed in the dropdown is **Pie Chart**. 

### Graph and Analytics Tabs
- Pie Chart
- Heatmap
- Analytics Data
- Revenue Analytics
- Simulation

### Heatmap Features
- Select store
- Select background
  - Simulation Layout
  - None
  - Image-based background
- Select start hour and end hour
- Render static heatmap
- Render heatmap video
- View render progress and status
- View summary tables
- Preview heatmap results inside the app
- Play, pause, and restart rendered heatmap videos

![alt](https://github.com/hvpham-yorku/project-group-12-0x5572414e657264/blob/Staging/assets/wikiPics/heatmap.png)

### Analytics Data Features
Dedicated analytics subtabs with refresh controls, progress bars, and status text for:

![alt](https://github.com/hvpham-yorku/project-group-12-0x5572414e657264/blob/Staging/assets/wikiPics/analyticsData.png)

#### Customer Aisle Analytics
- Most common gender by aisle
- Most common age by aisle

#### Customer Attributes Estimator
- Displays estimator label sets used by the module

#### Customer Product Analytics
- Most common gender by product
- Most common age by product

#### Section Time Analysis
- Time spent in aisle sections
- Total seconds, average seconds, and customer counts per section

#### Basket Analysis
- Summary
- Per-product analysis
- Product-pair analysis

### Revenue Analytics
- Revenue summary metrics
- Revenue by time
- Revenue by product
- Revenue by customer age
- Revenue by customer sex
- Time-based line chart, bar chart, and table views
- Product filters with **Select All** / **Clear All**
- Pie and bar chart views for category-based revenue breakdowns

### Basket Analytics
- Total transactions
- Total revenue
- Average basket size
- Average basket quantity
- Average basket value
- Product-level summaries
- Product-pair co-occurrence analysis
- Support, confidence, and lift metrics

### Simulation Features
- Render simulation video
- Refresh simulation information
- View simulation summary data
- View simulation aisle/category data
- Preview simulation output
- Play, pause, and restart simulation playback
- Jump to a specific frame in the simulation video

### Database and File Management
- Local SQLite database
- Stores, customers, aisles, products, cameras, paths, checkouts, purchases, and logs persisted locally
- Import generated sales CSV data into the database
- Wipe all database contents
- Delete orphaned video files not linked to database records

### Logging and Feedback
- Runtime logs displayed in the bottom log window
- User feedback for actions such as:
  - merge success/failure
  - zone load/save
  - CSV import results
  - render completion/failure
  - database wipe results
  - cleanup actions

## Tech Stack

### GUI Framework
- **Dear PyGui**: Used to implement the desktop graphical user interface, including menus, analytics tabs, playback controls, preview windows, and the logging panel.

### Database
- **SQLite**
- **Peewee ORM**: Used to define and manage the local database tables for stores, customers, aisles, products, cameras, paths, checkouts, purchases, and logs.

### Computer Vision / Media Processing
- **OpenCV**: Used for image handling, video reading, preview generation, face-based attribute estimation support, and media-processing utilities such as extracting first frames and blending images/videos.
- **Ultralytics YOLOv8**: Used in the codebase for person detection and tracking from video. 

### Supporting Libraries
- **NumPy**
- **Matplotlib**
- **Manim**
- **PyInstaller** for packaging/distribution support

## Current Limitations / Notes
- The application is a **local desktop tool**, not a deployed web platform.
- Some capabilities are more mature than others.
- The aisle-level customer attribute analytics appear to have logic issues in their current implementation, so those results should be treated cautiously.
- Some advanced capabilities, such as YOLO-based person tracking and face-based customer attribute estimation, exist in the codebase but are not clearly exposed as standard main-window workflows for normal end users in the inspected UI.

## Future Enhancements
- Integrate a clearer end-to-end workflow for converting uploaded store videos into tracked customer paths automatically
- Expose person tracking directly through the main UI
- Improve and verify aisle-level demographic analytics logic
- Expand charting options in the main custom graph panel
- Support broader real-world sales-data import workflows beyond the current CSV format
- Improve operator-facing help, troubleshooting, and export/reporting features