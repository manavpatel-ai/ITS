# Intelligent Traffic Surveillance System

This project is an Intelligent Traffic Surveillance System using Flask, YOLO-based vehicle detection, and PostgreSQL for analytics and traffic management.

## Features

- Real-time vehicle detection and counting using YOLO models
- Ambulance detection and emergency handling
- Adaptive traffic light control based on vehicle counts
- Analytics dashboard for traffic data
- REST API endpoints for integration and monitoring

## Project Structure

```
.
├── ana.py
├── app.py
├── app2.py
├── detection.py
├── model_init.py
├── requirements.txt
├── vehicle_counter.py
├── yolo12s.pt
├── yolov8n.pt
├── Models/
├── static/
├── templates/
├── test/
└── videos/
```

## Setup

1. **Clone the repository**

   ```sh
   git clone <your-repo-url>
   cd ITS
   ```

2. **Install dependencies**

   ```sh
   pip install -r requirements.txt
   ```

3. **Prepare the database**

   - Ensure PostgreSQL is running.
   - The app will attempt to create the database and tables automatically on first run.

4. **Add video files**

   - Place your lane video files as `Lane_1.mp4`, `Lane_2.mp4`, `Lane_3.mp4`, `Lane_4.mp4` in the `videos/` directory.

5. **Run the application**

   ```sh
   python app.py
   ```

   The app will be available at [http://127.0.0.1:5000](http://127.0.0.1:5000).

## API Endpoints

- `/` : Home page
- `/live_content` : Live video stream
- `/video_feed/<lane_id>` : Video feed for a specific lane
- `/traffic_states` : Get current traffic light states
- `/vehicle_counts` : Get current vehicle counts
- `/ambulance_status` : Get ambulance detection status
- `/analytics` : Analytics dashboard

## Testing

Unit and integration tests are in the [`test/`](test/) directory.

To run all tests:

```sh
python -m unittest discover test
```

## Requirements

See [`requirements.txt`](requirements.txt) for the full list.

## License

[MIT License](LICENSE) (add your license file if needed)

---

**Note:** Update database credentials in [`app.py`](app.py)