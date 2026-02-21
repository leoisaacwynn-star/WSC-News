# WSC-News
<!DOCTYPE html>
<html>
<head>
    <title>Ezra's WSC News</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #121212;
            color: #fff;
            margin: 20px;
        }
        h1 {
            color: #1E90FF;
            text-align: center;
        }
        .news-item {
            border: 1px solid #1E90FF;
            padding: 15px;
            margin: 10px 0;
            border-radius: 10px;
            background-color: #1c1c1c;
        }
        .news-date {
            color: #aaa;
            font-size: 0.9em;
        }
    </style>
</head>
<body>

<h1>WSC News Hub 🏁</h1>

<div id="news-container">
    <!-- News will appear here -->
</div>

<script>
    // Example: manually adding news
    const news = [
        {date: "21/02/2026", title: "Sauber Loophole Update!", content: "FIA deems Sauber loophole legal!"},
        {date: "21/02/2026", title: "Hayes wins Netherlands GP!", content: "Freddie clinched P1 off Santoro after a crazy last-lap battle."},
        {date: "14/02/2026", title: "UK GP Qualifying", content: "Ezra qualified P2, looking strong for the main race."},
        {date: "07/02/2026", title: "Qatar GP Update", content: "Rain chaos! Ezra finished P3 despite slippery conditions."}
    ];

    const container = document.getElementById("news-container");

    news.forEach(item => {
        const div = document.createElement("div");
        div.className = "news-item";
        div.innerHTML = `<div class="news-date">${item.date}</div>
                         <h2>${item.title}</h2>
                         <p>${item.content}</p>`;
        container.appendChild(div);
    });
</script>

</body>
</html>