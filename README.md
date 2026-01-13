# Simple HTTP Server

A basic HTTP server written in Java that listens on port 6996 and responds with the current date.

## How to Run

1. Compile: `javac SimpleHTTPServer.java`
2. Run: `java SimpleHTTPServer`
3. Test: Open browser to http://localhost:6996 or use `curl http://localhost:6996`

## Description

The server accepts incoming connections, sends a simple HTTP 200 OK response containing the current date, and prints the incoming request lines to the console.