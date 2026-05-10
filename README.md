<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Lonaskar Formulir - Tournament Season 1</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 20px;
        }

        .container {
            background: white;
            padding: 40px;
            border-radius: 20px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.1);
            max-width: 500px;
            width: 100%;
        }

        .header {
            text-align: center;
            margin-bottom: 30px;
        }

        .header h1 {
            color: #333;
            font-size: 28px;
            margin-bottom: 10px;
            font-weight: bold;
        }

        .header p {
            color: #666;
            font-size: 14px;
        }

        .form-group {
            margin-bottom: 20px;
        }

        label {
            display: block;
            font-weight: 600;
            color: #333;
            margin-bottom: 8px;
            font-size: 16px;
        }

        input[type="text"] {
            width: 100%;
            padding: 15px;
            border: 2px solid #e1e5e9;
            border-radius: 12px;
            font-size: 16px;
            transition: all 0.3s ease;
        }

        input[type="text"]:focus {
            outline: none;
            border-color: #667eea;
            box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
        }

        .team-group {
            background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
            padding: 20px;
            border-radius: 15px;
            margin-bottom: 25px;
            color: white;
        }

        .team-group label {
            color: white;
            margin-bottom: 10px;
        }

        .submit-btn {
            width: 100%;
            padding: 18px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            border: none;
            border-radius: 12px;
            font-size: 18px;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s ease;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .submit-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 25px rgba(102, 126, 234, 0.4);
        }

        .submit-btn:active {
            transform: translateY(0);
        }

        .whatsapp-btn {
            display: inline-flex;
            align-items: center;
            gap: 10px;
            background: #25D366;
            color: white;
            text-decoration: none;
            padding: 15px 25px;
            border-radius: 50px;
            font-weight: bold;
            font-size: 16px;
            margin-top: 20px;
            transition: all 0.3s ease;
            box-shadow: 0 5px 15px rgba(37, 211, 102, 0.4);
        }

        .whatsapp-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 25px rgba(37, 211, 102, 0.6);
        }

        .preview {
            background: #f8f9fa;
            padding: 20px;
            border-radius: 12px;
            margin-top: 20px;
            font-family: monospace;
            white-space: pre-wrap;
            border-left: 4px solid #25D366;
            display: none;
        }

        .copyright {
            text-align: center;
            margin-top: 30px;
            color: #666;
            font-size: 12px;
        }

        @media (max-width: 480px) {
            .container {
                padding: 30px 20px;
            }
            
            .header h1 {
                font-size: 24px;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>🏆 Lonaskar Formulir</h1>
            <p>Tournament Season 1 - Daftar Tim Anda</p>
        </div>

        <form id="tournamentForm">
            <!-- Nama Team -->
            <div class="team-group">
                <label for="teamName">🏟️ Nama Team</label>
                <input type="text" id="teamName" placeholder="Masukkan nama team Anda" required>
            </div>

            <!-- Player 1 -->
            <div class="form-group">
                <label>👤 Nickname 1</label>
                <input type="text" id="nickname1" placeholder="Nickname player 1" required>
            </div>
            <div class="form-group">
                <label>ID Player 1</label>
                <input type="text" id="playerId1" placeholder="ID player 1" required>
            </div>

            <!-- Player 2 -->
            <div class="form-group">
                <label>👤 Nickname 2</label>
                <input type="text" id="nickname2" placeholder="Nickname player 2" required>
            </div>
            <div class="form-group">
                <label>ID Player 2</label>
                <input type="text" id="playerId2" placeholder="ID player 2" required>
            </div>

            <!-- Player 3 -->
            <div class="form-group">
                <label>👤 Nickname 3</label>
                <input type="text" id="nickname3" placeholder="Nickname player 3" required>
            </div>
            <div class="form-group">
                <label>ID Player 3</label>
                <input type="text" id="playerId3" placeholder="ID player 3" required>
            </div>

            <!-- Player 4 -->
            <div class="form-group">
                <label>👤 Nickname 4</label>
                <input type="text" id="nickname4" placeholder="Nickname player 4" required>
            </div>
            <div class="form-group">
                <label>ID Player 4</label>
                <input type="text" id="playerId4" placeholder="ID player 4" required>
            </div>

            <!-- Cadangan -->
            <div class="form-group">
                <label>👤 Nickname Cadangan</label>
                <input type="text" id="nicknameCadangan" placeholder="Nickname cadangan" required>
            </div>
            <div class="form-group">
                <label>ID Cadangan</label>
                <input type="text" id="playerIdCadangan" placeholder="ID cadangan" required>
            </div>

            <button type="submit" class="submit-btn">📱 Kirim ke WhatsApp</button>
        </form>

        <div id="preview" class="preview"></div>

        <a id="whatsappLink" class="whatsapp-btn" target="_blank" style="display: none;">
            🚀 Kirim ke WhatsApp Admin
        </a>

        <div class="copyright">
            © 2026 Lonaskar Tournament. All rights reserved.
        </div>
    </div>

    <script>
        document.getElementById('tournamentForm').addEventListener('submit', function(e) {
            e.preventDefault();
            
            // Ambil semua data
            const teamName = document.getElementById('teamName').value;
            const nickname1 = document.getElementById('nickname1').value;
            const playerId1 = document.getElementById('playerId1').value;
            const nickname2 = document.getElementById('nickname2').value;
            const playerId2 = document.getElementById('playerId2').value;
            const nickname3 = document.getElementById('nickname3').value;
            const playerId3 = document.getElementById('playerId3').value;
            const nickname4 = document.getElementById('nickname4').value;
            const playerId4 = document.getElementById('playerId4').value;
            const nicknameCadangan = document.getElementById('nicknameCadangan').value;
            const playerIdCadangan = document.getElementById('playerIdCadangan').value;

            // Buat pesan WhatsApp
            const message = `fm tournamen lonaskar season 1

Team: ${teamName}

Nickname 1: ${nickname1}
ID: ${playerId1}
Nickname 2: ${nickname2}
ID: ${playerId2}
Nickname 3: ${nickname3}
ID: ${playerId3}
Nickname 4: ${nickname4}
ID: ${playerId4}
Nickname cadangan: ${nicknameCadangan}
ID cadangan: ${playerIdCadangan}

Dan terimakasih admin lonaskar`;

            // Encode message untuk URL
            const encodedMessage = encodeURIComponent(message);
            
            // 3 Nomor admin (acak)
            const adminNumbers = [
                '628815346307',
                '6287898435754', 
                '6287836820275'
            ];
            
            // Pilih nomor admin secara acak
            const randomAdmin = adminNumbers[Math.floor(Math.random() * adminNumbers.length)];
            const whatsappUrl = `https://wa.me/${randomAdmin}?text=${encodedMessage}`;
            
            // Tampilkan preview
            document.getElementById('preview').textContent = message;
            document.getElementById('preview').style.display = 'block';
            
            // Set link WhatsApp
            document.getElementById('whatsappLink').href = whatsappUrl;
            document.getElementById('whatsappLink').style.display = 'inline-flex';
            
            // Scroll ke WhatsApp button
            document.getElementById('whatsappLink').scrollIntoView({ behavior: 'smooth' });
        });

        // Validasi real-time
        document.querySelectorAll('input[required]').forEach(input => {
            input.addEventListener('blur', function() {
                if (this.value.trim() === '') {
                    this.style.borderColor = '#ff6b6b';
                } else {
                    this.style.borderColor = '#e1e5e9';
                }
            });
        });
    </script>
</body>
</html>
