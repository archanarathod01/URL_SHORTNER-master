\# URL Shortener



A full-stack URL shortening application built using the \*\*MERN stack\*\* (MongoDB, Express.js, React.js, Node.js). Convert long URLs into short, shareable links.



\##  Tech Stack



\*\*Frontend\*\*

\- React.js

\- Vite

\- JavaScript (ES6+)



\*\*Backend\*\*

\- Node.js

\- Express.js

\- MongoDB (Mongoose)



\##  Project Structure



```

URL\_SHORTNER-master/

├── BACKEND/           # Node.js + Express.js server, API routes, MongoDB models

└── FRONTEND/          # React.js client application (Vite)

```



\##  Installation \& Setup



\### Prerequisites

\- Node.js installed

\- MongoDB installed locally or a MongoDB Atlas connection string



\### 1. Clone the repository

```bash

git clone https://github.com/archanarathod01/URL\_SHORTNER-master.git

cd URL\_SHORTNER-master

```



\### 2. Setup Backend

```bash

cd BACKEND

npm install

```



Create a `.env` file inside the `BACKEND` folder and add:

```

PORT=5000

MONGO\_URI=your\_mongodb\_connection\_string

```



Run the backend server:

```bash

npm start

```



\### 3. Setup Frontend

```bash

cd ../FRONTEND

npm install

npm run dev

```



The frontend will run on `http://localhost:5173` (Vite default) and the backend on `http://localhost:5000` (or your configured port).



\##  Features

\- Shorten long URLs into compact links

\- Redirect short URLs to original destination

\- Click/analytics tracking (if implemented)

\- Clean and responsive UI



\##  Future Improvements

\- User authentication for managing personal links

\- Custom short URL aliases

\- QR code generation for shortened links

\- Link expiration settings



\##  Contributing

Contributions, issues, and feature requests are welcome. Feel free to check the \[issues page](https://github.com/archanarathod01/URL\_SHORTNER-master/issues).



\##  License

This project is licensed under the MIT License.

