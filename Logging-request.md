### Settings and Logging configuration

The settings and logging setup follow best practices from [FastAPI logging discussions](https://stackoverflow.com/questions/77001129/how-to-configure-fastapi-logging-so-that-it-works-both-with-uvicorn-locally-and).  
The configuration in `logging.py` defines a centralized logger that outputs to both the console and a log file (`app.log`) using consistent formatting and levels.  
It’s initialized through `get_logger()`, ensuring every module — including middleware, routes, and startup — uses the same structured logging setup.  
This approach provides clear visibility into application events both locally and in production environments.  

- Shared logger configured with `logging.config.dictConfig`  
- Outputs logs to **console** and **file**  
- Format includes level, timestamp, and message  
- Cached `get_logger()` ensures consistent reuse across modules  

### Middleware for Request Logging  
The middleware in `middleware.py` is based on the [FastAPI middleware guide](https://fastapi.tiangolo.com/tutorial/middleware/#create-a-middleware).  
It logs every incoming HTTP request with a unique ID, the request method and URL, execution time, and any raised exceptions.  
This helps trace and debug issues efficiently while measuring performance.  

- Generates a **unique request ID** for each request  
- Logs request start, completion, and error details  
- Measures and reports processing time in milliseconds  
- Integrated in `main.py` using `app.middleware("http")(log_requests)`  
