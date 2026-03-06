# StoreFlow Analytics – Software Wiki

## Table of Contents
1. Overview
2. Key Features
3. Architecture at a Glance
4. Installation & Setup
5. Running the Application
6. User Interface Guide
7. Core Workflows
8. Database & Data Model
9. Media Processing Details
10. Testing
11. Troubleshooting
12. FAQ

---

## 1. Overview
StoreFlow Analytics is a desktop application built with DearPyGui that helps analyze customer movement and camera feeds within retail stores. The system supports importing camera videos, merging multiple camera views into a single perspective, defining store zones/aisles, and storing structured data in a local SQLite database for later analytics.

**Primary goals:**
- Manage store data and customer movement
- Merge camera feeds into a unified view
- Define zones (aisles) for analytics
- Store and retrieve data locally

---

## 2. Key Features
- **Store management**: Add stores via a popup dialog
- **Camera feed merge**: Select multiple videos, align them via coordinates, and merge into a single file
- **Zone setup**: Define rectangular zones per store on a preview image
- **Local database storage**: Stores all data in SQLite (no external services required)
- **Logging system**: UI log view + database logging + audible warnings for severity 1

---

## 3. Architecture at a Glance
**Main building blocks:**
- **UI layer**: `src/pages/` (DearPyGui windows, menus, dialogs)
- **Logic layer**: `src/logic/` (media processing, singleton, estimators)
- **Database layer**: `src/database/` (Peewee models + CRUD managers)
- **Utilities**: `src/database/utils.py` and supporting helpers

**High-level flow:**
1. UI requests actions
2. Logic processes media and user interactions
3. Database stores structured results

---

## 4. Installation & Setup
1. Create and activate a Python virtual environment
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Run the application:
   ```bash
   python -m src.main
   ```

---

## 5. Running the Application
Main entry point:
```bash
python -m src.main
```
This sets up DearPyGui, initializes the UI, and creates the DB if necessary.

---

## 6. User Interface Guide

### 6.1 Main Window
Primary landing UI with menu access and log visibility.

PICTURE NEEDED HERE

### 6.2 Menu Bar
**File**
- Import Video Files (opens file import dialog)

**Data**
- Create merged camera video file
- Create aisles for store
- Add store
- Database wipe

**View**
- Theme selector

**Help**
- Wiki/Readme
- Delete Orphaned DB Videos

PICTURE NEEDED HERE

### 6.3 Camera Feeds Setup (Merge Window)
Used to select, position, and merge camera feeds.
- Select videos to merge
- Adjust alignment (Up/Down/Left/Right)
- Choose a store
- Press **Done** to merge and store result in DB

PICTURE NEEDED HERE

### 6.4 Camera Zones Setup (Zone Window)
Used to define rectangular zones/aisles for a store.
- Select store (auto-loads zones)
- Select a merged video from DB for preview
- Add/remove zones
- Move/resize zones
- Press **Done** to save zones to DB

PICTURE NEEDED HERE

### 6.5 Add Store Popup
Popup dialog under **Data → Add store**.
- Enter store name and owner
- Creates a store record

PICTURE NEEDED HERE

### 6.6 Wipe Database Popup
Popup dialog under **Data → Database wipe**.
- Permanently deletes all database records

PICTURE NEEDED HERE

---

## 7. Core Workflows

### 7.1 Import & Merge Camera Feeds
1. Open **Data → Create merged camera video file**
2. Import video files
3. Select videos and adjust alignment
4. Select a store
5. Press **Done** to merge and save

The merged file is stored in `assets/databaseVideos`, and its path is stored in the database for the chosen store.

### 7.2 Define Store Zones
1. Open **Data → Create aisles for store**
2. Select the store (zones auto-load)
3. Select a merged video for preview
4. Add/adjust zones
5. Press **Done** to save zones

Zones are stored as **Aisle** records in the database.

### 7.3 Cleanup Orphaned Videos
From **Help → Delete Orphaned DB Videos**:
- Removes files from `assets/databaseVideos` that are not referenced in the database

---

## 8. Database & Data Model
The app uses SQLite with Peewee ORM. Tables are defined in `src/database/database_setup.py` and accessed via `src/database/model_managers.py`.

### Key tables
- **Store**: basic store metadata
- **Customer**: customer visit records
- **Aisle**: zones/aisles (rectangles)
- **Camera**: merged video records (store_id + relative_file_path)
- **Path**: recorded path points
- **Checkout / Purchase**: transaction data
- **Log**: UI/system logs

### Example: Camera record
Stored via `add_camera(Camera(...))` after merging videos.
Fields:
- `store_id`
- `relative_file_path`

---

## 9. Media Processing Details

### 9.1 First Frame Extraction
Used for previews and zone setup:
- Extracted with OpenCV
- Saved as `.png` in `assets/pictures`

### 9.2 Merge & Blend Images
Used to preview combined camera feeds:
- Images are blended into a larger canvas
- Overlaps are averaged

### 9.3 Merge & Blend Videos
Used to generate merged camera feeds:
- Frames are read in parallel
- Frames are blended into a unified canvas
- Output written as `.mp4`

---

## 10. Testing
Tests are located in the `test/` folder. To run the non-database tests:
```bash
python runTests.py
```

These include:
- Media editor tests
- Singleton tests
- Path constructor tests
- UI logic tests (mocked)

---

## 11. Troubleshooting

### 11.1 “Texture not found” errors
- Ensure preview textures are created before `add_image` is called
- Avoid deleting textures during render frames

### 11.2 OpenCV write errors
- Ensure output paths include a valid extension (e.g., `.png` or `.mp4`)

### 11.3 Segmentation faults
- Typically caused by deleting DPG textures during rendering
- Use `set_value` instead of recreating textures

---

## 12. FAQ

**Q: Where are merged videos stored?**  
A: `assets/databaseVideos`

**Q: Can I delete orphaned video files?**  
A: Yes, via Help → Delete Orphaned DB Videos

**Q: How are zones stored?**  
A: Zones are stored as `Aisle` records in the database

**Q: How do I reset everything?**  
A: Use Data → Database wipe (permanently deletes all data)

---

End of Wiki
