# Pull image from docker library
FROM python:3.12-slim 

#says this is the backend part of your app. META DATA
LABEL com.example.expense.part="backend" 
#versioning your image. META DATA
LABEL com.example.expense.version="1.0.0"

# Everything will happen inside /app sets the working directory inside the container. all commands after this run inside /app
WORKDIR /app
#If the folder doesn’t exist, Docker automatically creates it.

#  Copy to app inside container, since it doesn't exist yet, docker creates the new app folder
# Docker caches layers. If requirements.txt hasn’t changed, Docker won’t reinstall all packages. This speeds up rebuilds.
COPY  requirements.txt .
# Copy requirements.txt first (for caching purposes)



# Install requirements without saving cache cuz I copy it after in my container. # Install Python dependencies
RUN pip install --no-cache-dir -r requirements.txt
#-r requirements.txt → installs all dependencies listed. After this step, your container has all Python packages ready.


# Copy the rest of your application
COPY . .
#Copies everything from your project host folder into /app in the container.
#This is after requirements.txt to leverage caching.
#Now all your code (app/main.py, etc.) is in the container.

# EXPOSE serves as metadata for humans and tooling -- it doesn't publish the port. Does NOT publish the port — -p is needed when running the container.
EXPOSE 5001

# CMD in exec format
# CMD → default command to run when the container starts.
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "5001"]
#Exec format ([]) → preferred because:
#No shell involved
#Arguments are not split unexpectedly
#uvicorn app.main:app → starts your FastAPI app
#--host 0.0.0.0 → tells uvicorn to listen on all interfaces (required for Docker)
#--port 5001 → port inside container

# Shell format
# CMD uvicorn app.main:app --host 0.0.0.0 --port 5001