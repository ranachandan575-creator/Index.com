<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mission: RS7</title>
    <style>
        body {
            background-color: #0b0b0b;
            color: #e0e0e0;
            font-family: 'Courier New', Courier, monospace;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
            overflow: hidden;
        }

        .container {
            text-align: center;
            border: 1px solid #333;
            padding: 40px;
            border-radius: 10px;
            box-shadow: 0 0 20px rgba(255, 20, 147, 0.2);
        }

        h1 { color: #ff1493; letter-spacing: 5px; }
        
        #secret-content { display: none; }

        .btn {
            background: transparent;
            color: #ff1493;
            border: 2px solid #ff1493;
            padding: 10px 20px;
            cursor: pointer;
            font-size: 1.2rem;
            transition: 0.3s;
        }

        .btn:hover {
            background: #ff1493;
            color: white;
            box-shadow: 0 0 15px #ff1493;
        }

        .heart { color: #ff1493; font-size: 3rem; margin-top: 20px; }
    </style>
</head>
<body>

    <div class="container" id="login-screen">
        <h1>ENCRYPTED DATA</h1>
        <p>Accessing Mission: <strong>RS7</strong></p>
        <p>Target: <strong>Simran</strong> | Agent: <strong>Rana</strong></p>
        <button class="btn" onclick="reveal()">ENTER CLEARANCE CODE</button>
    </div>

    <div class="container" id="secret-content">
        <h1>ACCESS GRANTED</h1>
        <p>Establishing secure connection...</p>
        <hr style="border: 0.5px solid #333;">
        <h2 style="color: #fff;">"Simran, will you make this my first and last 'First Propose Day'?"</h2>
        <p>Protocol <strong>SimRan-01</strong> is now active.</p>
        <div class="heart">❤</div>
        <p style="font-size: 0.8rem; margin-top: 20px;">[Data Permanently Saved to Rana's Heart]</p>
    </div>

    <script>
        function reveal() {
            document.getElementById('login-screen').style.display = 'none';
            document.getElementById('secret-content').style.display = 'block';
        }
    </script>
</body>
</html>
