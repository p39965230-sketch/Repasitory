<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Донат звёздами</title>
    <script src="https://telegram.org"></script>
    <style>
        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            background-color: var(--tg-theme-bg-color, #ffffff);
            color: var(--tg-theme-text-color, #000000);
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            height: 100vh;
            margin: 0;
            padding: 20px;
            box-sizing: border-box;
        }
        h2 { margin-bottom: 20px; text-align: center; }
        .grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 12px;
            width: 100%;
            max-width: 320px;
            margin-bottom: 20px;
        }
        button {
            background-color: var(--tg-theme-button-color, #3390ec);
            color: var(--tg-theme-button-text-color, #ffffff);
            border: none;
            border-radius: 12px;
            padding: 15px;
            font-size: 16px;
            font-weight: bold;
            cursor: pointer;
            transition: opacity 0.2s;
        }
        button:active { opacity: 0.7; }
        .custom-box {
            display: flex;
            gap: 8px;
            width: 100%;
            max-width: 320px;
        }
        input {
            flex: 1;
            padding: 12px;
            border-radius: 12px;
            border: 1px solid #ccc;
            font-size: 16px;
            outline: none;
        }
    </style>
</head>
<body>

    <h2>Выберите сумму доната ⭐</h2>

    <div class="grid">
        <button onclick="donate(10)">10 ⭐</button>
        <button onclick="donate(50)">50 ⭐</button>
        <button onclick="donate(100)">100 ⭐</button>
        <button onclick="donate(500)">500 ⭐</button>
    </div>

    <div class="custom-box">
        <input type="number" id="customAmount" placeholder="Своя сумма" min="1">
        <button onclick="donateCustom()">Оплатить</button>
    </div>

    <script>
        const tg = window.Telegram.WebApp;
        tg.expand(); // Разворачиваем на весь экран

        // Укажи здесь URL твоего бэкенда (например, через ngrok или с твоего сервера)
        const BACKEND_URL = "https://ТВОЙ_https://xn--b1afb6bcb.com";

        async function donate(stars) {
            if (!stars || stars < 1) {
                tg.showAlert("Введите корректное количество звёзд!");
                return;
            }

            try {
                // Запрашиваем у нашего бота ссылку на оплату
                const response = await fetch(BACKEND_URL, {
                    method: "POST",
                    headers: { "Content-Type": "application/json" },
                    body: JSON.stringify({ amount: parseInt(stars) })
                });
                
                const data = await response.json();

                if (data.invoice_link) {
                    // Открываем встроенное окно оплаты Telegram Stars
                    tg.openInvoice(data.invoice_link, function(status) {
                        if (status === "paid") {
                            tg.showAlert("Спасибо за донат! Звёзды успешно отправлены 🎉");
                            tg.close();
                        } else if (status === "failed") {
                            tg.showAlert("Ошибка при оплате.");
                        }
                    });
                } else {
                    tg.showAlert("Не удалось создать счёт.");
                }
            } catch (e) {
                tg.showAlert("Ошибка соединения с сервером: " + e.message);
            }
        }

        function donateCustom() {
            const val = document.getElementById("customAmount").value;
            donate(val);
        }
    </script>
</body>
</html>

