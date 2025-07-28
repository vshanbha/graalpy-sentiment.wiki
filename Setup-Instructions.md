## Requirements

- Java 17 or higher
- Maven
- Python 3.x
- TextBlob library for Python

## Setup Instructions

1. **Clone the repository:**

   ```
   git clone <repository-url>
   
   cd graalpy-sentiment
   ```

2. **Optional: Install Python dependencies:**

   This step is completely optional. However, if we want to modify the Python code, then it's a good idea to have a virtual environment for our Python project to manage dependencies:

   ```
   python3 -m venv .venv
   ```
   
   Then we need to activate the virtual environment:
   
   ```
   source .venv/bin/activate  # On Linux/macOS
   # .venv\Scripts\activate  # On Windows   
   ```
   
   The Python script sentiment_analysis.py uses the `textblob` library. 
   Therefore, we need to install it.  We can do this using pip:

   ```
   pip install -r requirements.txt
   ```
   
   We can now run the Python script inside the venv:
   
   ```
   export FLASK_APP=src/main/resources/sentiment_analysis_api.py
   export API_USERNAME=admin
   export API_PASSWORD=secret123
   flask run
   ```
   
   This command starts a Flask API server in dev mode, running on http://127.0.0.1:5000. The API can be tested using Curl or other utilities.

   ```
   curl -X POST -H "Content-Type: text/plain" -d "I love programming!" http://localhost:5000/analyze
   ```

   The Java application uses Graalpy to run the Python part, so the venv is not used at all. However, it helps in editing and testing the Python code independent of the Java dependencies, and it's much faster to work with Python this way. 
   
   
3. **Build the Java application:**

   Use Maven to build the project:
   
   ```
   mvn clean install
   ```
   
   This creates the executable jar inside the target directory. The jar would be named as graalpy-sentiment-<version>.jar

4. **Generate Basic Auth User:**

   Next, we need a username and password for basic auth purposes. 
   The jar includes a utility that will generate a compatible bcrypt password in the specified folder. \
   We are already using the `.test-secrets` for unit testing, so we can use the same folder:

   ```
   mvn exec:java -Dexec.mainClass="com.example.util.GenerateTestSecrets" -Dexec.args=".test-secrets/application.properties secret123"
   ```

5. **Run the Application:**

   Now the jar can be executed as:
  
   ```
   java -jar graalpy-sentiment-<version>.jar --spring.config.location=.test-secrets/
   ```
   
   Remember to replace the <version> placeholder with the actual version number and modify the `spring.config.location`, when not using the `.test-secrets` folder. 
   We can also run the Spring Boot application using:
   
   ```
   mvn spring-boot:run  --spring.config.location=.test-secrets/
   ```
   
6. **Access the API:**

   The API will be available at `http://localhost:8080/analyze` (or the port specified in `application.properties`). We can send a GET or POST request with the text to analyse.

7. **GraalVM runtime optimizations**

   In order to truly unleash the power of the GraalVM + GraalPy optimizations we need to ensure that the `reachability-metadata.json` is properly filled out with information on all runtime dependencies relevant to GraalVM's AOT compilation.
   Spring generates a lot of beans at runtime, which may not be present in the `reachability-metadata.json`, and in turn would cause the APIs to run slower. This happens every time new code gets added (e.g. new classes, new library dependencies) as the metadata will become out of date.
   If new code was added, we need to update the metadata file:
   
   ```
   $GRAALVM_HOME/bin/java -agentlib:native-image-agent=config-output-dir=src/main/resources/META-INF/native-image/com.example/graalpy-sentiment -jar target/graalpy-sentiment-<version>.jar
   ```
   
   This will regenerate the metadata file (`reachability-metadata.json`) and then future builds will be optimized.

8. **Creating native executable:**

   We can create a native executable file using the GraalVM. We need to ensure that we have the [GraalVM](https://www.oracle.com/uk/java/technologies/downloads/#graalvmjava24) installed on our build machine. Note that the GraalVM native executable only works on the platform on which we built the executable.
   
   The native image build command itself is already included in the `pom.xml` courtesy of Spring Boot:
   
   ```
   mvn -Pnative native:compile
   ```

   This produces an executable named `graalpy-sentiment` in the target folder. The compilation takes much longer than the jar compilation.
   
## Usage

To analyse sentiment, send a GET request to the `/analyze` endpoint with the `text` request parameter containing the text. For example:

```
http://localhost:8080/analyze?text=I love programming!
```

There is also a POST endpoint that expects the text as the request body:

```
curl -X POST -H "Content-Type: text/plain" -d "I love programming!" http://localhost:8080/analyze
```

The response will include the sentiment score and classification provided as a JSON output:

```
{"score": 0.625, "classification": "positive"}
```

## Docker Instructions

### Build a Docker Image

We can build a Docker image using the Spring Boot Maven plugin:

```
mvn clean spring-boot:build-image
```

### Run the Docker Container

To run the Docker container, use the following command:

```
docker run -d -p 8080:8080 --name your-sentiment-app your-image-name 
```

This will start the application inside a Docker container, mapping port 8080 on our host to port 8080 in the container.

### Providing an External Python Script

To provide an external Python script to the Docker container, we can mount a volume and set the `JAVA_OPTS` environment variable:

```
docker run -d -p 8080:8080 \ -v /path/to/your/python/scripts:/opt/python_scripts \ -e JAVA_OPTS="-Dexternal.python.script=/opt/python_scripts/external_sentiment_analysis.py" \ your-image-name
```

Explanation:

-   `-v /path/to/your/python/scripts:/opt/python_scripts`: This mounts the local directory `/path/to/your/python/scripts` on our host machine to the directory `/opt/python_scripts` inside the container.
-   `-e JAVA_OPTS="-Dexternal.python.script=/opt/python_scripts/external_sentiment_analysis.py"`: This sets the `JAVA_OPTS` environment variable to include the `-Dexternal.python.script` system property, pointing to the location of the Python script inside the container.

Ensure that the Python script is accessible inside the container at the specified path (`/opt/python_scripts/external_sentiment_analysis.py` in this example).
