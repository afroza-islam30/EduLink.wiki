The documentation tool used for this project is JSDoc. [Click here to view the file](https://github.com/afroza-islam30/EduLink/blob/main/Documentation%20tool.pdf) 
# JSDoc Installation Guide

JSDoc is a tool used for generating documentation from JavaScript code. Below is the installation process for **Windows**, **macOS**, and **Linux**.

## Prerequisites

Before you start, make sure you have the following installed:
- **Node.js** (which includes npm)
  - [Download Node.js](https://nodejs.org/)

To verify Node.js and npm are installed, run the following commands in your terminal or command prompt:

```bash
node -v
npm -v
```

Both commands should return the version numbers of Node.js and npm.

## Installation Steps

### 1. Install JSDoc on Windows

#### Open Command Prompt:
- Press `Win + R`, type `cmd`, and press Enter.

#### Install JSDoc Globally:
- Run the following command to install JSDoc globally on your system using npm:

    ```bash
    npm install -g jsdoc
    ```

#### Verify Installation:
- Once the installation is complete, verify that JSDoc is installed by running:

    ```bash
    jsdoc -v
    ```

This should display the installed version of JSDoc.

#### Optional: Install JSDoc Locally:
- If you prefer to install JSDoc locally in your project, navigate to your project directory and run:

    ```bash
    npm init -y
    npm install jsdoc --save-dev
    ```

---

### 2. Install JSDoc on macOS

#### Open Terminal:
- Press `Cmd + Space`, type `Terminal`, and press Enter.

#### Install JSDoc Globally:
- Run the following command to install JSDoc globally:

    ```bash
    npm install -g jsdoc
    ```

#### Verify Installation:
- After installation, verify JSDoc by checking its version:

    ```bash
    jsdoc -v
    ```

#### Optional: Install JSDoc Locally:
- Navigate to your project directory and run:

    ```bash
    npm init -y
    npm install jsdoc --save-dev
    ```

---

### 3. Install JSDoc on Linux

#### Open Terminal:
- Open the terminal by pressing `Ctrl + Alt + T`.

#### Install JSDoc Globally:
- Use the following command to install JSDoc globally:

    ```bash
    npm install -g jsdoc
    ```

#### Verify Installation:
- Check the version of JSDoc installed:

    ```bash
    jsdoc -v
    ```

#### Optional: Install JSDoc Locally:
- If you want to install JSDoc locally to your project directory, navigate to the project folder and run:

    ```bash
    npm init -y
    npm install jsdoc --save-dev
    ```

---

## Usage

After installing JSDoc, you can generate documentation for your JavaScript files by running the following command in your terminal:

```bash
jsdoc <input_files> --destination <output_directory>
