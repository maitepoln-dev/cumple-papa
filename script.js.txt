const pantallas = {
  inicio: document.getElementById("pantalla-inicio"),
  f1: document.getElementById("pantalla-f1"),
  futbol: document.getElementById("pantalla-futbol"),
  final: document.getElementById("pantalla-final")
};

function mostrarPantalla(nombre) {
  Object.values(pantallas).forEach((p) => p.classList.remove("activa"));
  pantallas[nombre].classList.add("activa");
}

// --- NIVEL 1: FÓRMULA 1 ---
const luces = Array.from(document.querySelectorAll("#semaforo .luz"));
const autoF1 = document.getElementById("auto-f1");
const estadoF1 = document.getElementById("estado-f1");
const btnF1 = document.getElementById("btn-f1");

let faseF1 = "esperando"; // "esperando" | "listo" | "terminado"
let inicioVerde = 0;
let timerSemaforo = null;

function iniciarNivelF1() {
  faseF1 = "esperando";
  autoF1.style.left = "10px";
  estadoF1.textContent = "Preparando semáforo...";
  luces.forEach((luz) => {
    luz.classList.remove("encendida", "verde");
  });

  luces.forEach((luz, idx) => {
    setTimeout(() => {
      if (faseF1 === "esperando") {
        luz.classList.add("encendida");
      }
    }, (idx + 1) * 450);
  });

  const demoraAleatoria = 2400 + Math.random() * 1500;
  timerSemaforo = setTimeout(() => {
    if (faseF1 === "esperando") {
      luces.forEach((luz) => {
        luz.classList.remove("encendida");
        luz.classList.add("verde");
      });
      faseF1 = "listo";
      inicioVerde = performance.now();
      estadoF1.textContent = "¡LUZ VERDE! ¡TOCALO YA!";
    }
  }, demoraAleatoria);
}

function manejarAccionF1() {
  if (!pantallas.f1.classList.contains("activa") || faseF1 === "terminado") return;

  if (faseF1 === "esperando") {
    clearTimeout(timerSemaforo);
    estadoF1.textContent = "¡Te adelantaste en la largada! Reintentando...";
    luces.forEach((luz) => luz.classList.remove("encendida", "verde"));
    setTimeout(iniciarNivelF1, 1100);
    return;
  }

  if (faseF1 === "listo") {
    const tiempoMs = Math.round(performance.now() - inicioVerde);
    faseF1 = "terminado";
    autoF1.style.left = "calc(100% - 185px)";
    estadoF1.textContent = `¡Vuelta rápida! Reacción: ${tiempoMs} ms. Pasando a la Selección...`;

    setTimeout(() => {
      iniciarNivelFutbol();
      mostrarPantalla("futbol");
    }, 1500);
  }
}

btnF1.addEventListener("click", manejarAccionF1);
document.addEventListener("keydown", (e) => {
  if (e.code === "Space" && pantallas.f1.classList.contains("activa")) {
    e.preventDefault();
    manejarAccionF1();
  }
});

// --- NIVEL 2: LA SCALONETA ---
const preguntasFutbol = [
  {
    pregunta: "¿En qué minuto fue la atajada histórica del Dibu en la final del Mundial?",
    opciones: [
      "Minuto 90+2",
      "Minuto 123 del alargue",
      "Minuto 78 del segundo tiempo"
    ],
    correcta: 1
  },
  {
    pregunta: "¿Cuántas estrellas borda hoy la camiseta de la Selección Argentina?",
    opciones: [
      "Dos estrellas",
      "Cuatro estrellas",
      "Tres estrellas"
    ],
    correcta: 2
  }
];

let indicePregunta = 0;
const preguntaEl = document.getElementById("pregunta-futbol");
const opcionesEl = document.getElementById("opciones-futbol");
const feedbackEl = document.getElementById("feedback-futbol");

function iniciarNivelFutbol() {
  indicePregunta = 0;
  feedbackEl.textContent = "";
  renderPregunta();
}

function renderPregunta() {
  const actual = preguntasFutbol[indicePregunta];
  preguntaEl.textContent = actual.pregunta;
  opcionesEl.innerHTML = "";

  actual.opciones.forEach((texto, idx) => {
    const btn = document.createElement("button");
    btn.className = "btn-opcion";
    btn.textContent = texto;
    btn.addEventListener("click", () => responderPregunta(idx === actual.correcta));
    opcionesEl.appendChild(btn);
  });
}

function responderPregunta(esCorrecta) {
  if (!esCorrecta) {
    feedbackEl.textContent = "¡El Dibu te la sacó! Probá otra opción.";
    return;
  }

  indicePregunta++;
  if (indicePregunta < preguntasFutbol.length) {
    feedbackEl.textContent = "¡Golazo! Vamos por la siguiente...";
    setTimeout(() => {
      feedbackEl.textContent = "";
      renderPregunta();
    }, 800);
  } else {
    feedbackEl.textContent = "¡GOL DE ARGENTINA! ¡Llegaste a la Copa y a tu carta!";
    setTimeout(() => {
      mostrarPantalla("final");
    }, 1100);
  }
}

// --- NAVEGACIÓN ---
document.getElementById("btn-empezar").addEventListener("click", () => {
  mostrarPantalla("f1");
  iniciarNivelF1();
});

document.getElementById("btn-reiniciar").addEventListener("click", () => {
  mostrarPantalla("inicio");
});