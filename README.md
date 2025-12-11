# loom-notion-embed
Embed a loom video into notion and have chapter links jump to the embedded video rather than the loom video

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Framer Blog SOP — Loom Chapters</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 2rem;
      max-width: 700px;
    }
    iframe {
      width: 100%;
      height: 400px;
      border: none;
      border-radius: 12px;
      margin-bottom: 2rem;
    }
    h2 {
      margin-bottom: 0.5rem;
    }
    .chapters {
      display: flex;
      flex-direction: column;
      gap: 12px;
    }
    .chapter-link {
      color: #1a73e8;
      text-decoration: none;
      font-weight: 500;
      font-size: 1rem;
    }
    .chapter-link:hover {
      text-decoration: underline;
    }
  </style>
</head>
<body>

  <h2>📹 Framer CMS — Blog Post SOP</h2>
  <iframe 
    id="loomVideo"
    src="https://www.loom.com/embed/92fbc08291464c1299d9aa4b1c5f6f1b"
    allowfullscreen
  ></iframe>

  <div class="chapters">
    <h3>📌 Chapters</h3>
    <a href="#" class="chapter-link" onclick="seekTo(12)">Accessing the Blog Section (0:12)</a>
    <a href="#" class="chapter-link" onclick="seekTo(26)">Adding a New Blog Post (0:26)</a>
    <a href="#" class="chapter-link" onclick="seekTo(187)">Setting Featured Status & Categories (3:07)</a>
    <a href="#" class="chapter-link" onclick="seekTo(242)">Uploading Images & PDFs (4:02)</a>
    <a href="#" class="chapter-link" onclick="seekTo(294)">Creating a Call to Action (4:54)</a>
    <a href="#" class="chapter-link" onclick="seekTo(310)">SEO Considerations (5:10)</a>
    <a href="#" class="chapter-link" onclick="seekTo(334)">Saving & Publishing the Blog Post (5:34)</a>
    <a href="#" class="chapter-link" onclick="seekTo(366)">Managing Blog Order & Deleting Posts (6:06)</a>
    <a href="#" class="chapter-link" onclick="seekTo(374)">Adding New Blog Categories (6:14)</a>
  </div>

  <script>
    function seekTo(seconds) {
      const embedUrl = `https://www.loom.com/embed/92fbc08291464c1299d9aa4b1c5f6f1b?t=${seconds}`;
      document.getElementById("loomVideo").src = embedUrl;
    }
  </script>

</body>
</html>
