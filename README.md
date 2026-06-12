# Encrypted Data Transfer

A Java desktop application that hides secret text inside images using **LSB (Least Significant Bit) steganography**, then lets authenticated users decode those messages or email steganographed images to other registered users.

Built with Java Swing, MySQL, and JavaMail.

## Features

- **User registration and login** — accounts stored in a MySQL database
- **Encode (embed)** — hide a text message inside a carrier image without visible changes
- **Decode** — extract the hidden message from a PNG or BMP image
- **Email sharing** — send the steganographed image as an attachment to other users in the system via Gmail SMTP

## How it works

The app embeds data in the **least significant bit of the red channel** of each pixel:

1. A 32-bit integer stores the message length
2. The message bytes follow, one bit per pixel

Because only the lowest bit changes, the image looks unchanged to the human eye. **Lossless formats (PNG, BMP) are required** — JPEG compression would destroy the hidden data.

```
Original image  →  Embed text in LSBs  →  Steganographed PNG/BMP  →  Decode  →  Original text
```

## Prerequisites

| Requirement | Version / notes |
|-------------|-----------------|
| Java JDK | 8+ |
| MySQL | Local server on port `3306` |
| IDE (optional) | NetBeans (recommended) or any Java IDE |
| JAR dependencies | See [Dependencies](#dependencies) |

## Database setup

Create a database and table for user accounts:

```sql
CREATE DATABASE project;
USE project;

CREATE TABLE login (
  Email    VARCHAR(255) NOT NULL,
  Username VARCHAR(255) NOT NULL,
  Password VARCHAR(255) NOT NULL
);
```

The application connects with:

- **Host:** `localhost:3306`
- **Database:** `project`
- **User:** `root`
- **Password:** *(empty by default — update in source if yours differs)*

Connection strings appear in `LoginFrame.java` and `Signup.java`.

## Dependencies

The project uses these external libraries (configured in `nbproject/project.properties`):

- [MySQL Connector/J](https://dev.mysql.com/downloads/connector/j/)
- [JavaMail API](https://javaee.github.io/javamail/) (`javax.mail-1.6.2.jar`)
- [JavaBeans Activation Framework](https://github.com/eclipse-ee4j/activation) (`activation-2.2.1.jar`)

If you open the project in NetBeans, update the JAR paths under **Project Properties → Libraries** to point to your local copies.

## Getting started

### NetBeans

1. Clone the repository
2. Open the cloned repository folder as a NetBeans project
3. Add/configure the JAR dependencies listed above
4. Start MySQL and create the `login` table
5. Run the project — main class is `loginn.Home`

### Ant (command line)

From the project root:

```bash
ant jar
java -cp "build/classes:path/to/mysql-connector.jar:path/to/javax.mail.jar:path/to/activation.jar" loginn.Home
```

Adjust the classpath to match where your JAR files live.

## Usage

1. **Launch** the app — the home screen offers **Signup** and **Login**
2. **Sign up** with email, username, and password
3. **Log in** with your credentials
4. Choose an action:
   - **ENCODE** — open an image, enter a message, embed it, save as PNG/BMP, or mail it to other users
   - **DECODE** — open a steganographed PNG/BMP image and extract the hidden message

### Encode workflow

1. Click **Open** and select a carrier image (JPG, PNG, GIF, TIFF, BMP, etc.)
2. Type your secret message
3. Click **Embed** to preview the steganographed image
4. Click **Save into new file** to export (PNG or BMP recommended)
5. Optionally click **Mail** to send the image to registered users

### Decode workflow

1. Click **Open** and select a PNG or BMP file that contains embedded data
2. Click **Decode** to read the hidden message

## Project structure

```
.
├── src/loginn/
│   ├── Home.java          # Entry point — signup / login menu
│   ├── Signup.java        # User registration
│   ├── LoginFrame.java    # Authentication
│   ├── Decision.java      # Choose encode or decode
│   ├── EmbedMessage.java  # Steganography encoder + email
│   └── DecodeMessage.java # Steganography decoder
├── nbproject/             # NetBeans project config
├── build.xml              # Ant build script
└── manifest.mf
```

## Email configuration

Outbound mail uses Gmail SMTP (`smtp.gmail.com:587`). Before using the **Mail** feature, configure valid sender credentials in `EmbedMessage.java` and ensure the Gmail account has an [App Password](https://support.google.com/accounts/answer/185833) enabled if 2FA is on.

## Security notes

This project is intended for learning and demonstration. Be aware that:

- Passwords are stored in plain text in MySQL
- Database and SMTP credentials are hardcoded in source files
- LSB steganography is not strong encryption — it provides concealment, not cryptographic security

Do not use this pattern in production without proper password hashing, secret management, and encryption.

## Author

Hem
