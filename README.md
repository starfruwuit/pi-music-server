# pi-music-server
raspberry-pi-based music server with <big> library capacity and custom housing. for listening anywhere. but for this repo specifically, it's more for listening in my kitchen.

## Information:
Operating System: Ubuntu Server

List of Hardware:
  - Raspberry Pi
  - e-ink screen
  - e-ink screen driver
  - wall-power conversion system
  - battery management system (do more research into whether this is necessary. how much to worry about data loss?)
  - scroll wheel (possibly doubling as a button)
  - rewind, play/pause, and fast-forward buttons
  - a few additional programmable buttons for things I forgot
  - output which connects to stereo and speakers
  - Housing (TBD=to be designed)
  - Ethernet setup, eventually

Firmware and Software:
  - Plex running music
  - display management program (runs on device startup):
      - fetches relevant plex data & sends commands to plex about which music to play
      - handles button inputs
      - handles music library browsing
      - manages display
  - Possibly Nicotine+ for file-sharing and file acquisition?
  - maybe some sort of music library manager

File Structure: ~/Music/AlbumName/
