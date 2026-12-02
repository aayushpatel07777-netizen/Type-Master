# Type-Master Website

#Index. html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TypeMaster - Typing Speed Test</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header>
        <h1>⌨️ TypeMaster</h1>
        <p>Improve Your Typing Speed</p>
    </header>

    <main class="container">

        <h2>Typing Speed Test</h2>

        <div class="settings-box">
            <div class="control-group">
                <h3>Level</h3>
                <select id="level">
                    <option value="easy">Easy</option>
                    <option value="medium" selected>Medium</option>
                    <option value="hard">Hard</option>
                </select>
            </div>

            <div class="control-group">
                <h3>Duration</h3>
                <select id="duration">
                    <option value="30">30 Seconds</option>
                    <option value="60" selected>1 Minute</option>
                    <option value="120">2 Minutes</option>
                    <option value="300">5 Minutes</option>
                    <option value="600">10 Minutes</option>
                </select>
            </div>
        </div>

        <div class="stats">
            <div>
                <h3 id="timer">60</h3>
                <p>Seconds</p>
            </div>

            <div>
                <h3 id="wpm">0</h3>
                <p>WPM</p>
            </div>

            <div>
                <h3 id="accuracy">100%</h3>
                <p>Accuracy</p>
            </div>
        </div>

        <p id="text">
            Select level and press Start to begin.
        </p>

        <textarea id="input"
            placeholder="Start typing here..."
            disabled></textarea>

        <button id="startBtn">Start Test</button>

    </main>

    <script src="script.js"></script>
</body>
</html>
