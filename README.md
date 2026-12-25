# Task list (Java servlets + JSP)

A small task manager written for a Java EE exam in March 2023: add tasks, delete them, and move them up or down.

**Practised here:** a layered design, servlets, JSP, and the DAO and singleton patterns.

| Layer | Package | Role |
|---|---|---|
| Presentation | `com.project.presentation` | Servlets, plus `listTask.jsp` |
| Business | `com.project.business` | `Services` interface and its implementation |
| Data | `com.project.dao` | `TaskDao` interface with an in-memory implementation |
| Model | `com.project.beans` | `Task` |

## Build it

First fix line 70 of `pom.xml`, where a tag was cut off: change `</depende-` to `</dependencies>`. Then run:

```bash
./mvnw package
```

The build needs Java 11 or later and creates a `.war` file in `target/`. Deploy it to a server that supports Jakarta Servlet 5, such as Tomcat 10.

The same exercise in JavaScript: [examNode](https://github.com/OuadieZerhouni/examNode).

> Exam work, kept as it was written and not maintained. Tasks are kept in memory and are lost when the server restarts.
