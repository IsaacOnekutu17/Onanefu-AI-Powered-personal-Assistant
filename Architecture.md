Project Architecture section 
1. Components Frontend for user interaction. Backend API for logic and endpoints. Postgres database to store meetings and next steps External services via Zoom,Google Meet,Microsft Teams for recording and transcription.
2. Data Flow Meeting happens on Zoom or other external services. Backend receives data via POST API, V1 meetings capture while Backend sends audio to transcription services. Transcribe and extract save next step next in Postgres. Frontend calls GET API, V1 meetings to list them.
3.Tech Choices, Backend handles API and integrations. Frontend is web or mobile Postgres for data storage. Auth to ensure users only see their own meetings.
