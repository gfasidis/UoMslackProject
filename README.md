# UoMslack

**University of Macedonia · Software Engineering · 2017**

UoMslack is a Java desktop application for course discussions and file sharing. Students and instructors can find a course by department and year, join its discussion, and share files alongside messages.

**Java Swing · TCP sockets · MySQL · JDBC · JavaMail**

## From sign-in to discussion

| Create an account | Choose a department and year |
|:---:|:---:|
| ![Registration with a university email address](docs/screenshots/registration.png) | ![Department and year selection](docs/screenshots/login.png) |
| **Browse courses** | **Join a discussion** |
| ![Applied Informatics course list](docs/screenshots/courses.png) | ![Course discussion with subscription and file controls](docs/screenshots/discussion.png) |

These original macOS screenshots come from the team's 2017 presentation and design documents. They show an early interface. The source in this repository includes later revisions.

## How it works

The Swing client uses separate TCP connections for database requests and file transfers. For example, when a student enters a course, the client requests its posts through the database service. Downloading an attachment uses a separate file service. A Swing timer refreshes posts, online users and files every 20 seconds.

```mermaid
flowchart LR
    C[Java Swing client] -->|Course data via TCP| D[Database server]
    D -->|JDBC| M[(MySQL)]
    C -->|File transfers via TCP| F[File server]
    F --> S[(File storage)]
    C -->|JavaMail| E[Email service]
```

| Component | Responsibility |
| --- | --- |
| [Connections](src/Connections.java) | Probes a randomly selected port for each service and retries until it connects. |
| [CourseChat](src/CourseChat.java) | Displays messages, files and online users, and manages subscriptions. |
| [DatabaseClass](src/DatabaseClass.java) | Reads course data and sends updates to the database service. |
| [FileClient](src/FileClient.java) | Transfers file contents over a dedicated socket. |

The MySQL schema separates the course catalog (`departments`, `courses`) from accounts (`users`), discussions (`posts`), subscriptions (`subscribes`) and file metadata (`files`).

## Concurrent connections

The two servers in [UoMslack_Servers.zip](UoMslack_Servers.zip) each start **10 worker threads**. Each worker listens on its own TCP port, handles one connection, closes the listening socket and then reopens it for the next request.

| Service | Entry point | TCP ports |
| --- | --- | --- |
| Course data and subscriptions | `Server` | 10000–10009 |
| Uploads and downloads | `FileServer` | 20000–20009 |

The client closes its probe connection before sending the actual request. A successful probe does not reserve the port. Another client can choose the same port, and a worker may still be reopening its socket when the next request arrives.

### Local test results

Ten Java client processes ran concurrently on localhost. Each client requested a synthetic user's course subscriptions, uploaded a file and downloaded it for a byte-for-byte comparison. A JDBC test double supplied the subscription data and recorded up to **10 simultaneous queries**. The file service used real sockets and local files.

| Port selection | Pause before each file operation | Correct subscription results | Matching file round trips |
| --- | ---: | ---: | ---: |
| One port per client | None | 10/10 | 2/10 |
| One port per client | 100 ms | 10/10 | 10/10 |
| Automatic, as implemented in the client | None | 22/30 | 0/30 |
| Automatic, as implemented in the client | 100 ms | 21/30 | 20/30 |

Each fixed-port test ran once. Each automatic test ran three times with ten clients per run. Counts include all clients that started, including those that stopped before file transfer. The fixed ports and pauses were test controls only.

**Limitations.** The servers processed concurrent requests, but the automatic tests produced connection resets and incomplete transfers. The timing results are specific to this local test. A full session with the Swing interface, live MySQL and email delivery remains unverified.

## Team and contribution

Project Unicorn was a 12-member student team at the University of Macedonia. George Fasidis contributed to the file transfer client and server work. The team's June 2017 inspection report records his review of corrupted downloads and concurrent connections on both servers.

## Build the desktop client

This is an archived course project. The client compiles with JDK 21 using the four libraries in `Extrernal jars` (original folder spelling). The original `LoginPage.java` uses Windows-1253 for Greek text. The following commands create a UTF-8 build copy and leave the source files untouched. Run them from the repository root on macOS or Linux.

```sh
mkdir -p build/classes build/src
cp src/*.java build/src/
iconv -f WINDOWS-1253 -t UTF-8 src/LoginPage.java > build/src/LoginPage.java
javac -proc:none -encoding UTF-8 -cp 'Extrernal jars/*' -d build/classes build/src/*.java
cp src/logo.png build/classes/
```

The entry point is [Main](src/Main.java). Keep the repository root as the working directory so the client can load the `Icons` folder.

### Running a local demonstration

The historical services are external dependencies. Compilation alone does not provide a working chat session. Use an isolated local environment with synthetic accounts and a test mailbox.

1. Review the server and database archives locally. Create a MySQL database named `uomslackdb` from the table definitions and seed it with synthetic data.
2. Configure local JDBC credentials and a writable file storage directory. Compile the two server entry points separately and include MySQL Connector/J on the database server classpath at runtime. Start both services. Match the client's port lists to the listeners you actually start.
3. Point `DatabaseClass` and `FileClient` to localhost. The original client tries ports 10000–10009 and 20000–20009 respectively. Replace the historical mail configuration with a local test service before using registration or recovery.
4. Recompile after configuration changes. With the services running and a graphical desktop available, launch the client with `java -cp 'build/classes:Extrernal jars/*' Main`.

The desktop client was compiled with OpenJDK 21. Keep the legacy services on a private test machine and use loopback addresses for both listeners.
