// =========================================================
// Portafolio · JavaScript
// 1) Abrir y cerrar el menú en celulares
// 2) Mostrar el año actual en el pie de página
// =========================================================

// 1. Menú móvil
const menuButton = document.getElementById("menu-btn");
const menu = document.getElementById("menu");

function cerrarMenu() {
  menu.classList.remove("abierto");
  menuButton.setAttribute("aria-expanded", "false");
  menuButton.setAttribute("aria-label", "Abrir menú");
}

menuButton.addEventListener("click", () => {
  const abierto = menu.classList.toggle("abierto");
  menuButton.setAttribute("aria-expanded", String(abierto));
  menuButton.setAttribute("aria-label", abierto ? "Cerrar menú" : "Abrir menú");
});

// Cerrar el menú al elegir una sección
menu.querySelectorAll("a").forEach((enlace) => {
  enlace.addEventListener("click", cerrarMenu);
});

// Cerrar el menú con la tecla Escape
document.addEventListener("keydown", (e) => {
  if (e.key === "Escape" && menu.classList.contains("abierto")) {
    cerrarMenu();
    menuButton.focus();
  }
});

// 2. Año actual en el pie de página
document.getElementById("anio").textContent = new Date().getFullYear();
