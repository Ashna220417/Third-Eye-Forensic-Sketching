# 👁️ Third-Eye Forensic Sketching

> A web-based forensic sketching and criminal matching system designed to assist crime investigation through digital sketch creation, facial matching, confidence scores, and criminal record management.

---

## 📌 Overview

**Third-Eye Forensic Sketching** is a web-based system developed to support crime investigation through digital forensic sketch creation and criminal face matching.

The system allows users to either **upload a photograph of a suspected criminal** or **create a forensic sketch using individual facial components** such as eyes, nose, hair, head shape, lips, and spectacles.

Once the sketch or photograph is available, authorized personnel can use it to search the criminal database for potential matches. The system displays a list of matching faces along with their **confidence scores**, where a higher confidence score indicates a stronger potential match.

A **criminal report** associated with a matched individual can also be accessed.

If no suitable match is found, the newly created forensic sketch can be **added to the criminal database for future searches**.

---

## ✨ Key Features

- ✏️ **Forensic Sketch Creation** — Create a suspect sketch using individual facial components such as eyes, nose, hair, head shape, lips, and spectacles.
- 🖼️ **Image Upload** — Upload a photograph of a suspected criminal for matching.
- 🔍 **Criminal Face Matching** — Compare a sketch or photograph against records in the criminal database.
- 📊 **Confidence Scores** — Display confidence scores for potential matches.
- 👤 **Matching Face Results** — View a list of potential matching individuals.
- 📋 **Criminal Reports** — View the available report associated with a matched criminal record.
- 🗃️ **Criminal Database Management** — Add newly created sketches to the database when no suitable match is found.
- 🌐 **Web-Based Interface** — Provides an accessible interface for sketch creation and criminal record searching.

---

## 🛠️ Tech Stack

### Frontend

- **React / Angular**
- **JavaScript**

### Backend

- **Flask**
- **Python**
- **Node.js**

### Database

- **MongoDB**

### AI / Machine Learning

- **TensorFlow**

---

## 🧠 How It Works

The system follows a workflow from suspect image or sketch creation to criminal matching and record management.

```text
Create Sketch / Upload Photo
            ↓
       Suspect Image
            ↓
    Facial Matching Process
            ↓
      Criminal Database
            ↓
   Potential Matching Faces
            ↓
    Confidence Scores
            ↓
       Match Found?
        ↙       ↘
      Yes        No
       ↓          ↓
Criminal Report  Add Sketch
                 to Database
                 for Future Searches

```
---

## 🎯 Purpose

The project aims to provide a digital approach to forensic sketch creation and criminal identification by combining:

- Forensic sketch creation
- Image upload and processing
- Facial matching
- Machine learning
- Criminal database management
- Web-based investigation support

The system is designed to assist investigators in narrowing down potential matches during crime investigation.

---

## 🚀 Getting Started

### Clone the Repository

```bash
git clone https://github.com/AshnaKazii/Third-Eye-Forensic-Sketching.git
cd Third-Eye-Forensic-Sketching
Install Dependencies
Install the required dependencies for the frontend and backend according to the project configuration.
Run the Application
Start the frontend and backend components according to the project's configuration.

```
###👥 Contributors
- **Ashna Kazi**
- **Juveriya Khan**
- **Fawwaz Shaikh**
