---
title: 'Study Tracker'
description: 'A pocket-sized device that helps you track your studying time and reminds you to take breaks'
pubDate: 'Dec 24 2026'
heroImage: '../../assets/study-tracker.jpg'
---

I built a pocket-sized study tracker as a christmas present for my sister who does a lot of studying – to make her life easier by helping her track her sessions and by reminding her to take breaks.

Because I don't know a lot about electronics or 3D printing, I took a pre-built device (an M5Stack StickS3) which contains an ESP32-S3, a small battery and a display etc. in a nice compact case.
I then wrote some C++ code for it that handles the UI, the time tracking itself and makes the device act as a WiFi client for the other side of the project: The web UI.

<div class="mx-auto mb-6 w-56 sm:float-right sm:ml-8 [&_p]:my-0 [&_img]:my-0 [&_img]:rounded-xl">

![Study Tracker web UI](../../assets/study-tracker-webui.png 'Study Tracker web UI')

</div>

If you hold both the front and the side button, you get to a menu which lets you display a QR code on the tracker's screen.
Scanning that QR code takes you to the web interface where you can log in.
Once you're logged in, you can see stats about your studying (like week's total, streak etc.).
You can also create topics for specific exams, and assign them a due date and a color.

The server's backend code is written in Python with FastAPI because I needed an API – and fast. (We were getting close to christmas.)
The database is just a small SQLite database.
The frontend is a Vue application with TailwindCSS (+daisyUI).
The server software is hosted on my server at home via a Docker image.

On the tracker's side, the most current topic will be the one that will be assigned to focus sessions.
(Holding the front button also allows you to "exit" this topic and just assign no topic at all.)
After the session is done, the tracker then sends the session data to the server before it goes to sleep, where it is then visible on the web UI.
