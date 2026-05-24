
ScanMate is a mobile application designed to bridge the gap between physical chess boards and digital analysis.

Chess players have always had to choose between the tactile experience of an over-the-board game and the analytical power of software tools — ScanMate eliminates that trade-off.

By pointing your phone camera at any physical board, ScanMate uses a custom-trained computer vision pipeline to recognize the position in real time and track every move as it happens. The resulting game feeds directly into a Stockfish-powered analysis engine, all without leaving the app.

Whether you want to quickly scan a position mid-game, record an entire tournament game from start to finish, or set up any position for deep engine analysis, ScanMate handles it through a single mobile interface. No special board, no embedded sensors, no internet-connected pieces — just a phone and a chessboard.

📺 [ScanMate - Video Demonstration](https://youtu.be/9tf8UBQ1B8c?si=LNTc6At6FCs526eh)

### ScanMate is buit from:

* Scan Board — Capture a single still image → get the FEN of the current position instantly.

* Scan Game — Record a live game frame-by-frame. The server tracks every move and returns the full move list in SAN notation.

* Review & Analyze — Step through the game, edit the position, run Stockfish analysis, and see the best-move arrow on the board.

* Friends & Challenges — Issue position challenges to friends and play real-time games over the app.

### The system is split into three independent services:

* server (ML) — Python FastAPI, YOLOv11, OpenCV, Stockfish.
* API server — Node.js / Express / MongoDB / Socket.IO.
* Mobile app — React Native.