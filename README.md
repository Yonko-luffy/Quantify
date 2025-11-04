# Dynamic Quiz Platform

A flexible and scalable web application for creating, taking, and analyzing quizzes. Built with Flask and PostgreSQL, this platform is designed for both educational and assessment purposes.

## The "Why"

This project was born out of a real-world need. While preparing for an online assessment with a tight time constraint—50 aptitude and reasoning questions in just 30 minutes—I discovered a gap in the market. There were no platforms that offered both time-based quizzes and the specific question types I needed. This inspired me to build a solution myself: a powerful, flexible quiz engine that could be adapted for various assessment scenarios.

While the time-based feature is a future goal, the current platform is a robust foundation, showcasing a wide range of modern web development practices.

## Live Demo

[Link to Live Demo]() (Coming Soon)

## Features

This platform is packed with features designed to provide a rich and secure experience for users, editors, and administrators.

*   **Modular and Scalable Architecture:** Built using Flask Blueprints, the application is organized into logical components (authentication, quiz, admin), making it easy to maintain, scale, and add new features. This demonstrates an understanding of building production-ready applications.

*   **Advanced User and Role Management:** A three-tiered role system (`user`, `editor`, `admin`) provides granular control over permissions. Users can take quizzes, while editors can manage question banks, and admins have full system oversight.

*   **Dynamic Quiz and Question Engine:** Quizzes are not static. They are dynamically generated from a categorized question bank. This allows for the creation of targeted assessments from a large and varied pool of questions.

*   **Comprehensive Performance Analytics:** The platform tracks every quiz attempt, providing detailed results and performance metrics. Users can review their history, see their scores, and analyze their answers, offering valuable feedback for improvement.

*   **Security-First Design:** Security is a top priority. The application employs modern security best practices, including Argon2 for strong password hashing and CSRF (Cross-Site Request Forgery) protection on all forms, ensuring data integrity and user safety.

## Tech Stack

*   **Backend:** Python, Flask, Flask-SQLAlchemy, Flask-Login, Gunicorn
*   **Database:** PostgreSQL
*   **Security:** Flask-WTF (for CSRF protection), Argon2 (for password hashing)
*   **Frontend:** Jinja2, HTML, CSS, JavaScript

## Getting Started

Follow these instructions to get the project up and running on your local machine for development and testing purposes.

### Prerequisites

*   Python 3.8+
*   PostgreSQL
*   Git

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/your-username/your-repo-name.git
    cd your-repo-name
    ```

2.  **Create and activate a virtual environment:**
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows, use `venv\Scripts\activate`
    ```

3.  **Install the dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Set up the database:**
    - Make sure your PostgreSQL server is running.
    - Create a new database and a user with privileges for that database.

5.  **Configure environment variables:**
    - Copy the template file:
      ```bash
      cp .env.template .env
      ```
    - Open the `.env` file and fill in your database URI, secret key, and other configuration details.

6.  **Run the application:**
    ```bash
    flask run
    ```
    The application will be available at `http://127.0.0.1:5000`.

## Contributing

Contributions are welcome! If you have a suggestion or find a bug, please open an issue to discuss it.

## Future Enhancements

The roadmap for this project includes several exciting features, most notably:

*   **Time-Based Quiz Mode:** The original inspiration for the project! This will allow quiz creators to set time limits for quizzes.
*   **Expanded Question Types:** Support for different question formats, such as fill-in-the-blanks and matching.
*   **Public API:** An API for integrating the quiz platform with other applications.

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.
