# Agencia de Viajes Waveless – Prueba Técnica
Este proyecto es una maquetación responsive y accesible de la web de la agencia de viajes ficticia **Waveless**. Está desarrollado únicamente con **HTML5 y SCSS (BEM)**, sin frameworks de JavaScript, siguiendo buenas prácticas de accesibilidad y diseño adaptable.

## Ejecución en local
1. **Clonar el repositorio**
   ```bash
   git clone https://github.com/LeonarEQ/agencia-viajes-waveless-prueba-tecnica.git
   cd agencia-viajes-waveless-prueba-tecnica
2. **Instalar dependencias**
   ```bash
   npm install
3. **Levantar compilador de SCSS a CSS**
   ```bash
   npm run sass
4. **Ver el proyecto**
   ```bash
   Abrir el archivo index.html en tu navegador

## Decisiones técnicas
En este proyecto decidí enfocarme únicamente en HTML semántico y CSS (SCSS con BEM) porque el objetivo principal era demostrar un dominio profundo en la maquetación responsive y accesible, siguiendo de forma estricta el design system y respetando el pixel perfect del diseño original.  

Puse especial atención en la accesibilidad y en el detalle, aplicando etiquetas semánticas, roles y atributos `aria-*` para que la web sea usable también con lectores de pantalla y tecnologías asistivas. El responsive se resolvió únicamente con media queries, lo que garantiza una experiencia fluida en desktop, tablet y mobile.  

Si en un futuro este proyecto tuviera que escalar hacia algo más complejo, mi experiencia me permite pasarlo a angular con typescript para (dashboards, motores de reserva, gestión de usuarios, integración de APIs externas) o react ( mejor expriencia de usuario, UI, SEO y carga rápida). También poría ser una fusión de los dos. Pero para esta prueba, el enfoque estuvo 100% en mostrar un dominio técnico en maquetación pura y el cuidado por los detalles del diseño además de la accesbilidad.  

Gracias de antemano por la oportunidad.