const responseDiv = document.getElementById('response');
const avatarImg = document.getElementById('avatar');
const nextBtn = document.getElementById('nextBtn');
const startBtn = document.getElementById('startBtn');
const audioPremio = document.getElementById('audioPremio');

let pasoActual = 0;
let talkingInterval = null;

function mostrarPaso() {
  const paso = pasosGuia[pasoActual];
  responseDiv.textContent = paso.texto;
  speakWithAvatar(paso.texto, paso.final);
  if (paso.final) {
    nextBtn.style.display = "none";
  } else {
    nextBtn.style.display = "block";
  }
}

nextBtn.onclick = () => {
  pasoActual++;
  if (pasoActual < pasosGuia.length) {
    mostrarPaso();
  }
};

startBtn.onclick = () => {
  startBtn.style.display = "none";
  nextBtn.style.display = "block";
  mostrarPaso();
};

function speakWithAvatar(text, esFinal) {
  if ('speechSynthesis' in window) {
    const utter = new SpeechSynthesisUtterance(text);
    utter.lang = 'es-MX';
    utter.rate = 1;
    utter.pitch = 1.1;

    function setVoice() {
      const voices = window.speechSynthesis.getVoices();
      const sabinaVoice = voices.find(v =>
        v.name.toLowerCase().includes('sabina') && v.lang === 'es-MX'
      );
      if (sabinaVoice) {
        utter.voice = sabinaVoice;
      } else {
        const fallback = voices.find(v => v.lang === 'es-MX');
        if (fallback) utter.voice = fallback;
      }
      talkingInterval = setInterval(() => {
        avatarImg.src = avatarImg.src.includes('cerrado')
          ? 'assets/avatar_abierto.png'
          : 'assets/avatar_cerrado.png';
      }, 200);

      utter.onend = () => {
        clearInterval(talkingInterval);
        avatarImg.src = 'assets/avatar_cerrado.png';
        if (esFinal && audioPremio) {
          audioPremio.play();
        }
      };

      window.speechSynthesis.speak(utter);
    }

    if (window.speechSynthesis.getVoices().length === 0) {
      window.speechSynthesis.onvoiceschanged = setVoice;
    } else {
      setVoice();
    }
  }
}

// Mostrar solo el mensaje de bienvenida al cargar
window.onload = () => {
  responseDiv.textContent = pasosGuia[0].texto;
  nextBtn.style.display = "none";
  startBtn.style.display = "block";
};
