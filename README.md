[index.html](https://github.com/user-attachments/files/36842251/index.html)
[script.js](https://github.com/user-attachments/files/36842258/script.js)[style.css](https://github.com/user-attachments/files/36842261/style.css)
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    min-height: 100vh;
    background: linear-gradient(
        135deg,
        #10152c,
        #172b50,
        #10152c
    );

    font-family: Arial, sans-serif;
    color: white;

    display: flex;
    justify-content: center;
    align-items: center;

    padding: 15px;
}

.game-container {
    width: 100%;
    max-width: 950px;
    text-align: center;
}

h1 {
    font-size: clamp(25px, 5vw, 42px);
    color: #63ff9c;
    text-shadow: 0 0 15px #35ff80;
    margin-bottom: 20px;
}

.stats {
    display: flex;
    justify-content: space-between;
    padding: 12px;
    font-weight: bold;
    font-size: 15px;
}

#game {
    display: block;
    width: 100%;
    background: #b9eaff;
    border: 3px solid #63ff9c;
    border-radius: 15px;
    box-shadow: 0 0 25px #35ff8050;
    touch-action: none;
}

.message {
    margin: 15px auto;
}

.message h2 {
    color: #63ff9c;
    margin-bottom: 10px;
}

.message p {
    margin-bottom: 15px;
    font-size: 14px;
}

button {
    border: none;
    border-radius: 12px;
    background: #39d978;
    color: #10251b;
    font-weight: bold;
    font-size: 17px;
    padding: 14px 30px;
    cursor: pointer;
}

button:active {
    transform: scale(0.96);
}

.jump-button {
    display: none;
    width: 100%;
    margin-top: 15px;
    padding: 20px;
    font-size: 20px;
    background: #63ff9c;
}

.hint {
    margin-top: 15px;
    color: #b9c9e8;
    font-size: 13px;
}

@media (max-width: 600px) {
    body {
        align-items: flex-start;
        padding: 15px 8px;
    }

    .stats {
        font-size: 12px;
    }

    .jump-button {
        display: block;
    }

    .hint {
        font-size: 11px;
    }
}
