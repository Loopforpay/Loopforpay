
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Loopforpay</title>

<style>
* { box-sizing: border-box; }

body {
  margin: 0;
  background: #09090d;
  color: white;
  font-family: Arial, sans-serif;
}

header {
  height: 60px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 18px;
  background: #111118;
  position: fixed;
  top: 0;
  width: 100%;
  z-index: 10;
}

.logo {
  font-size: 21px;
  font-weight: bold;
  color: #a78bfa;
}

#feed {
  height: 100dvh;
  overflow-y: auto;
  scroll-snap-type: y mandatory;
  scrollbar-width: none;
}

#feed::-webkit-scrollbar { display: none; }

.video {
  height: 100dvh;
  scroll-snap-align: start;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 65px 12px 70px;
  position: relative;
}

.player {
  width: 100%;
  max-width: 450px;
  aspect-ratio: 9 / 16;
  max-height: 78dvh;
  background: #20202a;
  border-radius: 16px;
  overflow: hidden;
}

iframe {
  width: 100%;
  height: 100%;
  border: 0;
}

.actions {
  position: absolute;
  right: 16px;
  bottom: 100px;
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.actions button {
  background: #252532;
  color: white;
  border: 1px solid #555;
  border-radius: 50%;
  width: 48px;
  height: 48px;
  font-size: 21px;
}

footer {
  position: fixed;
  bottom: 0;
  width: 100%;
  padding: 15px;
  background: #111118;
  display: flex;
  justify-content: space-around;
  z-index: 10;
}

footer span { color: #c4b5fd; }
</style>
</head>

<body>

<header>
  <div class="logo">LOOPFORPAY</div>
  <span>∞</span>
</header>

<main id="feed"></main>

<footer>
  <span>⌂ Inicio</span>
  <span>♡ Favoritos</span>
  <span>◉ Perfil</span>
</footer>

<script>
const videos = [
  {
    id: "M7lc1UVf-VE",
    title: "Video de prueba"
  },
  {
    id: "aqz-KE-bpKQ",
    title: "Video de ejemplo 2"
  }
];

// Mezclar los videos aleatoriamente
videos.sort(() => Math.random() - 0.5);

const feed = document.getElementById("feed");

videos.forEach((video, index) => {
  const section = document.createElement("section");
  section.className = "video";

  section.innerHTML = `
    <div class="player">
      <iframe
        src="https://www.youtube-nocookie.com/embed/${video.id}?playsinline=1&rel=0"
        title="${video.title}"
        allow="autoplay; encrypted-media; picture-in-picture"
        allowfullscreen>
      </iframe>
    </div>

    <div class="actions">
      <button onclick="like(this)">♡</button>
      <button onclick="nextVideo()">↓</button>
    </div>
  `;

  feed.appendChild(section);
});

function like(button) {
  button.textContent =
    button.textContent === "♡" ? "♥" : "♡";
}

function nextVideo() {
  const current = Math.round(
    feed.scrollTop / feed.clientHeight
  );
  const next = current + 1;

  if (next < feed.children.length) {
    feed.children[next].scrollIntoView({
      behavior: "smooth"
    });
  } else {
    feed.scrollTo({ top: 0, behavior: "smooth" });
  }
}
</script>

</body>
</html>

