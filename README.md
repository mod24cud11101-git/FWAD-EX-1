# EX-01 – Developing a Simple Webserver

## AIM

To develop a simple webserver to serve HTML pages and display the list of protocols in the TCP/IP Protocol Suite.

## DESIGN STEPS

1. Create the HTML content.
2. Design the webserver workflow.
3. Implement the webserver using Python.
4. Import the necessary modules.
5. Configure the HTTP request handler.
6. Start an HTTP server on port 8000.
7. Run the Python script.
8. Serve the HTML page.
9. Check the server for errors.
10. Open the browser and navigate to `http://127.0.0.1:8000`.

## PROGRAM

### 1. webserver2.py

```python
from http.server import HTTPServer, SimpleHTTPRequestHandler
import os

# Set the folder containing index.html
os.chdir(os.path.dirname(os.path.abspath(__file__)))

# Create the web server
server_address = ("", 8000)
http_server = HTTPServer(
    server_address,
    SimpleHTTPRequestHandler
)

print("Web server started successfully!")
print("Open http://localhost:8000 in your browser.")
print("Press Ctrl+C to stop the server.")

try:
    http_server.serve_forever()
except KeyboardInterrupt:
    print("\nWeb server stopped.")
    http_server.server_close()
```

### 2. index.html

The HTML page displays student details, an introduction to TCP/IP and its four layers with their protocols.

### 3. Execution Command

```bash
python webserver2.py
```

## OUTPUT

### Screenshot 1 – TCP/IP Protocol Suite

![TCP/IP Protocol Suite - Screenshot 1](output/output1.png)

### Screenshot 2 – TCP/IP Protocol Layers

![TCP/IP Protocol Suite - Screenshot 2](output/output2.png)

## RESULT

Thus, the program for implementing a Simple Webserver to serve HTML pages and display the TCP/IP Protocol Suite was executed successfully.