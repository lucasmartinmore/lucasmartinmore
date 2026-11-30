# ¡Buenas, soy Lucas! 👋

### Técnico Universitario en Programación | Desarrollador Full Stack 💻

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1b6b70,100:208b90&height=180&section=header&text=Lucas%20Martín%20Moré&fontSize=42&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Full%20Stack%20Developer%20%7C%20Angular%20%E2%80%A2%20NestJS%20%E2%80%A2%20TypeScript&descAlignY=60&descSize=16" width="100%" />
</p>

<p align="center">
  Construyendo aplicaciones web escalables y modernas que combinan arquitecturas limpias en el backend con experiencias de usuario intuitivas.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/lucasmartinmore" target="_blank">
    <img src="https://img.shields.io/badge/CONECTAR-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:lucasmoremartin@gmail.com">
    <img src="https://img.shields.io/badge/EMAIL-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>

---

### 🎯 Sobre Mí

Desarrollador Full Stack recién recibido como **Técnico Universitario en Programación**, con formación en programación estructurada y orientada a objetos (**C, Java, Python**) y especialización en desarrollo web moderno con **Angular, TypeScript, Node.js, NestJS y bases de datos SQL y NoSQL**.

Me enfoco en diseñar soluciones completas: desde el modelado de bases de datos y APIs RESTful hasta interfaces reactivas y responsivas listas para producción.

```typescript
class Developer {
  nombre: string;
  rol: string;
  ubicacion: string;
  idiomas: string[];

  constructor() {
    this.nombre = "Lucas Martín Moré";
    this.rol = "Full Stack Developer";
    this.ubicacion = "Buenos Aires, Argentina";
    this.idiomas = ["Español", "Inglés técnico"];
  }

  lenguajes(): string[] {
    return ["TypeScript", "JavaScript", "Java", "C", "Python", "SQL"];
  }

  habilidadesFrontend(): string[] {
    return ["Angular", "HTML5", "CSS3", "Bootstrap"];
  }

  habilidadesBackendYDatos(): Record<string, string[]> {
    return {
      frameworks: ["Node.js", "NestJS"],
      basesDeDatos: ["PostgreSQL", "Supabase", "MongoDB"],
      herramientas: ["Git", "GitHub", "Vercel", "Postman"]
    };
  }
}
```

---

### 🚀 Stack Tecnológico

<table>
  <tr>
    <td valign="top" width="50%">
      <h4>Lenguajes & Frontend</h4>
      <p>
        <img src="https://img.shields.io/badge/JAVA-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" />
        <img src="https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white" />
        <img src="https://img.shields.io/badge/PYTHON-3776AB?style=for-the-badge&logo=python&logoColor=white" />
        <img src="https://img.shields.io/badge/TYPESCRIPT-007ACC?style=for-the-badge&logo=typescript&logoColor=white" />
        <img src="https://img.shields.io/badge/JAVASCRIPT-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />
        <img src="https://img.shields.io/badge/ANGULAR-DD0031?style=for-the-badge&logo=angular&logoColor=white" />
        <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" />
        <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" />
        <img src="https://img.shields.io/badge/BOOTSTRAP-563D7C?style=for-the-badge&logo=bootstrap&logoColor=white" />
      </p>
    </td>
    <td valign="top" width="50%">
      <h4>Backend, Bases de Datos & Herramientas</h4>
      <p>
        <img src="https://img.shields.io/badge/NODE.JS-43853D?style=for-the-badge&logo=node.js&logoColor=white" />
        <img src="https://img.shields.io/badge/NESTJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white" />
        <img src="https://img.shields.io/badge/POSTGRESQL-316192?style=for-the-badge&logo=postgresql&logoColor=white" />
        <img src="https://img.shields.io/badge/SUPABASE-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white" />
        <img src="https://img.shields.io/badge/MONGODB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white" />
        <img src="https://img.shields.io/badge/GIT-F05032?style=for-the-badge&logo=git&logoColor=white" />
        <img src="https://img.shields.io/badge/GITHUB-100000?style=for-the-badge&logo=github&logoColor=white" />
        <img src="https://img.shields.io/badge/VERCEL-000000?style=for-the-badge&logo=vercel&logoColor=white" />
        <img src="https://img.shields.io/badge/POSTMAN-FF6C37?style=for-the-badge&logo=postman&logoColor=white" />
      </p>
    </td>
  </tr>
</table>

---

### 💼 Proyectos Destacados

<details>
  <summary>🎬 <b>Cinemore</b> - Sistema Integral de Gestión y Venta de Entradas de Cine</summary>
  <br>
  Aplicación web Full Stack para la gestión de cartelera, venta de entradas, selección interactiva de butacas y administración operativa de un complejo de cines.<br><br>
  <b>Características clave:</b>
  <ul>
    <li>Cartelera dinámica, estrenos en preventa y propuestas de películas por usuarios</li>
    <li>Mapa de sala interactivo con estados de butacas y lista de espera con ventana de tiempo</li>
    <li>Candy bar, cupones de descuento, programa de fidelización por puntos y generación de tickets PDF con QR</li>
    <li>Notificaciones en tiempo real (Supabase Realtime), roles configurables y seguridad con políticas RLS</li>
  </ul>
  <b>Tecnologías:</b> <code>Angular</code> <code>TypeScript</code> <code>Signals</code> <code>Supabase</code> <code>PostgreSQL</code> <code>Vercel</code><br><br>
  🔗 <a href="https://tp1-programacion-iv-more-lucas.vercel.app" target="_blank">Ver demo en vivo</a> | 💻 <a href="https://github.com/lucasmartinmore/tp1_programacionIV_MoreLucas" target="_blank">Ver repositorio</a>
</details>

<details>
  <summary>🍔 <b>MorfiApp</b> - Red Social Gastronómica & Plataforma de Publicaciones</summary>
  <br>
  Aplicación web progresiva (PWA) Full Stack estilo red social para compartir reseñas, fotos y publicaciones gastronómicas, con panel de administración y métricas.<br><br>
  <b>Características clave:</b>
  <ul>
    <li>Autenticación segura con JWT, interceptores HTTP y control de acceso por roles (usuario / administrador)</li>
    <li>Feed paginado en cuadrícula, creación de publicaciones con subida de imágenes y sistema de comentarios</li>
    <li>Dashboard administrativo con alta/baja lógica de usuarios y gráficos estadísticos interactivos por rango de fechas</li>
    <li>Pipes y directivas personalizadas, junto con soporte instalable PWA</li>
  </ul>
  <b>Tecnologías:</b> <code>Angular</code> <code>TypeScript</code> <code>Node.js</code> <code>NestJS</code> <code>MongoDB</code> <code>Bootstrap</code> <code>Chart.js</code><br><br>
  🔗 <a href="https://tp2-programacion-iv-more-lucas-ocdb.vercel.app/" target="_blank">Ver demo en vivo</a> | 💻 <a href="https://github.com/lucasmartinmore" target="_blank">Ver repositorio</a>
</details>

---

### 📊 Estadísticas de GitHub

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=lucasmartinmore&show_icons=true&theme=tokyonight&hide_border=true" alt="Estadísticas de GitHub" />
</p>
<p align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=lucasmartinmore&layout=compact&theme=tokyonight&hide_border=true" alt="Lenguajes más usados" />
</p>

---

### 🎯 Actualmente

* 🔭 Buscando mi primera oportunidad profesional como **Desarrollador Full Stack / Frontend / Backend**
* 🌱 Profundizando en arquitecturas escalables con **Angular, NestJS y bases de datos SQL / NoSQL**
* 💬 Preguntame sobre desarrollo web con TypeScript, APIs REST o modelado de bases de datos
* ⚡ Dato curioso: Me gusta diseñar interfaces con identidad visual propia y cuidar tanto la experiencia del usuario como la seguridad del backend

---

<p align="center">
  💡 <b>¡Construyamos algo increíble juntos!</b>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/lucasmartinmore" target="_blank">
    <img src="https://img.shields.io/badge/CONECTAR%20EN%20LINKEDIN-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="Conectar en LinkedIn" />
  </a>
  <a href="mailto:lucasmoremartin@gmail.com">
    <img src="https://img.shields.io/badge/ENVIAR%20EMAIL-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Enviar Email" />
  </a>
</p># ¡Buenas, soy Lucas! 👋

### Técnico Universitario en Programación | Desarrollador Full Stack 💻

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1b6b70,100:208b90&height=180&section=header&text=Lucas%20Martín%20Moré&fontSize=42&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Full%20Stack%20Developer%20%7C%20Angular%20%E2%80%A2%20NestJS%20%E2%80%A2%20TypeScript&descAlignY=60&descSize=16" width="100%" />
</p>

<p align="center">
  Construyendo aplicaciones web escalables y modernas que combinan arquitecturas limpias en el backend con experiencias de usuario intuitivas.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/lucasmartinmore" target="_blank">
    <img src="https://img.shields.io/badge/CONECTAR-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:lucasmoremartin@gmail.com">
    <img src="https://img.shields.io/badge/EMAIL-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>

---

### 🎯 Sobre Mí

Desarrollador Full Stack recién recibido como **Técnico Universitario en Programación**, con formación en programación estructurada y orientada a objetos (**C, Java, Python**) y especialización en desarrollo web moderno con **Angular, TypeScript, Node.js, NestJS y bases de datos SQL y NoSQL**.

Me enfoco en diseñar soluciones completas: desde el modelado de bases de datos y APIs RESTful hasta interfaces reactivas y responsivas listas para producción.

```typescript
class Developer {
  nombre: string;
  rol: string;
  ubicacion: string;
  idiomas: string[];

  constructor() {
    this.nombre = "Lucas Martín Moré";
    this.rol = "Full Stack Developer";
    this.ubicacion = "Buenos Aires, Argentina";
    this.idiomas = ["Español", "Inglés técnico"];
  }

  lenguajes(): string[] {
    return ["TypeScript", "JavaScript", "Java", "C", "Python", "SQL"];
  }

  habilidadesFrontend(): string[] {
    return ["Angular", "HTML5", "CSS3", "Bootstrap"];
  }

  habilidadesBackendYDatos(): Record<string, string[]> {
    return {
      frameworks: ["Node.js", "NestJS"],
      basesDeDatos: ["PostgreSQL", "Supabase", "MongoDB"],
      herramientas: ["Git", "GitHub", "Vercel", "Postman"]
    };
  }
}
```

---

### 🚀 Stack Tecnológico

<table>
  <tr>
    <td valign="top" width="50%">
      <h4>Lenguajes & Frontend</h4>
      <p>
        <img src="https://img.shields.io/badge/JAVA-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" />
        <img src="https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white" />
        <img src="https://img.shields.io/badge/PYTHON-3776AB?style=for-the-badge&logo=python&logoColor=white" />
        <img src="https://img.shields.io/badge/TYPESCRIPT-007ACC?style=for-the-badge&logo=typescript&logoColor=white" />
        <img src="https://img.shields.io/badge/JAVASCRIPT-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />
        <img src="https://img.shields.io/badge/ANGULAR-DD0031?style=for-the-badge&logo=angular&logoColor=white" />
        <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" />
        <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" />
        <img src="https://img.shields.io/badge/BOOTSTRAP-563D7C?style=for-the-badge&logo=bootstrap&logoColor=white" />
      </p>
    </td>
    <td valign="top" width="50%">
      <h4>Backend, Bases de Datos & Herramientas</h4>
      <p>
        <img src="https://img.shields.io/badge/NODE.JS-43853D?style=for-the-badge&logo=node.js&logoColor=white" />
        <img src="https://img.shields.io/badge/NESTJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white" />
        <img src="https://img.shields.io/badge/POSTGRESQL-316192?style=for-the-badge&logo=postgresql&logoColor=white" />
        <img src="https://img.shields.io/badge/SUPABASE-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white" />
        <img src="https://img.shields.io/badge/MONGODB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white" />
        <img src="https://img.shields.io/badge/GIT-F05032?style=for-the-badge&logo=git&logoColor=white" />
        <img src="https://img.shields.io/badge/GITHUB-100000?style=for-the-badge&logo=github&logoColor=white" />
        <img src="https://img.shields.io/badge/VERCEL-000000?style=for-the-badge&logo=vercel&logoColor=white" />
        <img src="https://img.shields.io/badge/POSTMAN-FF6C37?style=for-the-badge&logo=postman&logoColor=white" />
      </p>
    </td>
  </tr>
</table>

---

### 💼 Proyectos Destacados

<details>
  <summary>🎬 <b>Cinemore</b> - Sistema Integral de Gestión y Venta de Entradas de Cine</summary>
  <br>
  Aplicación web Full Stack para la gestión de cartelera, venta de entradas, selección interactiva de butacas y administración operativa de un complejo de cines.<br><br>
  <b>Características clave:</b>
  <ul>
    <li>Cartelera dinámica, estrenos en preventa y propuestas de películas por usuarios</li>
    <li>Mapa de sala interactivo con estados de butacas y lista de espera con ventana de tiempo</li>
    <li>Candy bar, cupones de descuento, programa de fidelización por puntos y generación de tickets PDF con QR</li>
    <li>Notificaciones en tiempo real (Supabase Realtime), roles configurables y seguridad con políticas RLS</li>
  </ul>
  <b>Tecnologías:</b> <code>Angular</code> <code>TypeScript</code> <code>Signals</code> <code>Supabase</code> <code>PostgreSQL</code> <code>Vercel</code><br><br>
  🔗 <a href="https://tp1-programacion-iv-more-lucas.vercel.app" target="_blank">Ver demo en vivo</a> | 💻 <a href="https://github.com/lucasmartinmore/tp1_programacionIV_MoreLucas" target="_blank">Ver repositorio</a>
</details>

<details>
  <summary>🍔 <b>MorfiApp</b> - Red Social Gastronómica & Plataforma de Publicaciones</summary>
  <br>
  Aplicación web progresiva (PWA) Full Stack estilo red social para compartir reseñas, fotos y publicaciones gastronómicas, con panel de administración y métricas.<br><br>
  <b>Características clave:</b>
  <ul>
    <li>Autenticación segura con JWT, interceptores HTTP y control de acceso por roles (usuario / administrador)</li>
    <li>Feed paginado en cuadrícula, creación de publicaciones con subida de imágenes y sistema de comentarios</li>
    <li>Dashboard administrativo con alta/baja lógica de usuarios y gráficos estadísticos interactivos por rango de fechas</li>
    <li>Pipes y directivas personalizadas, junto con soporte instalable PWA</li>
  </ul>
  <b>Tecnologías:</b> <code>Angular</code> <code>TypeScript</code> <code>Node.js</code> <code>NestJS</code> <code>MongoDB</code> <code>Bootstrap</code> <code>Chart.js</code><br><br>
  🔗 <a href="https://tp2-programacion-iv-more-lucas-ocdb.vercel.app/" target="_blank">Ver demo en vivo</a> | 💻 <a href="https://github.com/lucasmartinmore" target="_blank">Ver repositorio</a>
</details>

---

### 📊 Estadísticas de GitHub

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=lucasmartinmore&show_icons=true&theme=tokyonight&hide_border=true" alt="Estadísticas de GitHub" />
</p>
<p align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=lucasmartinmore&layout=compact&theme=tokyonight&hide_border=true" alt="Lenguajes más usados" />
</p>

---

### 🎯 Actualmente

* 🔭 Buscando mi primera oportunidad profesional como **Desarrollador Full Stack / Frontend / Backend**
* 🌱 Profundizando en arquitecturas escalables con **Angular, NestJS y bases de datos SQL / NoSQL**
* 💬 Preguntame sobre desarrollo web con TypeScript, APIs REST o modelado de bases de datos
* ⚡ Dato curioso: Me gusta diseñar interfaces con identidad visual propia y cuidar tanto la experiencia del usuario como la seguridad del backend

---

<p align="center">
  💡 <b>¡Construyamos algo increíble juntos!</b>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/lucasmartinmore" target="_blank">
    <img src="https://img.shields.io/badge/CONECTAR%20EN%20LINKEDIN-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="Conectar en LinkedIn" />
  </a>
  <a href="mailto:lucasmoremartin@gmail.com">
    <img src="https://img.shields.io/badge/ENVIAR%20EMAIL-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Enviar Email" />
  </a>
</p># ¡Buenas, soy Lucas! 👋

### Técnico Universitario en Programación | Desarrollador Full Stack 💻

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1b6b70,100:208b90&height=180&section=header&text=Lucas%20Martín%20Moré&fontSize=42&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Full%20Stack%20Developer%20%7C%20Angular%20%E2%80%A2%20NestJS%20%E2%80%A2%20TypeScript&descAlignY=60&descSize=16" width="100%" />
</p>

<p align="center">
  Construyendo aplicaciones web escalables y modernas que combinan arquitecturas limpias en el backend con experiencias de usuario intuitivas.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/lucasmartinmore" target="_blank">
    <img src="https://img.shields.io/badge/CONECTAR-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:lucasmoremartin@gmail.com">
    <img src="https://img.shields.io/badge/EMAIL-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>

---

### 🎯 Sobre Mí

Desarrollador Full Stack recién recibido como **Técnico Universitario en Programación**, con formación en programación estructurada y orientada a objetos (**C, Java, Python**) y especialización en desarrollo web moderno con **Angular, TypeScript, Node.js, NestJS y bases de datos SQL y NoSQL**.

Me enfoco en diseñar soluciones completas: desde el modelado de bases de datos y APIs RESTful hasta interfaces reactivas y responsivas listas para producción.

```typescript
class Developer {
  nombre: string;
  rol: string;
  ubicacion: string;
  idiomas: string[];

  constructor() {
    this.nombre = "Lucas Martín Moré";
    this.rol = "Full Stack Developer";
    this.ubicacion = "Buenos Aires, Argentina";
    this.idiomas = ["Español", "Inglés técnico"];
  }

  lenguajes(): string[] {
    return ["TypeScript", "JavaScript", "Java", "C", "Python", "SQL"];
  }

  habilidadesFrontend(): string[] {
    return ["Angular", "HTML5", "CSS3", "Bootstrap"];
  }

  habilidadesBackendYDatos(): Record<string, string[]> {
    return {
      frameworks: ["Node.js", "NestJS"],
      basesDeDatos: ["PostgreSQL", "Supabase", "MongoDB"],
      herramientas: ["Git", "GitHub", "Vercel", "Postman"]
    };
  }
}
```

---

### 🚀 Stack Tecnológico

<table>
  <tr>
    <td valign="top" width="50%">
      <h4>Lenguajes & Frontend</h4>
      <p>
        <img src="https://img.shields.io/badge/JAVA-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" />
        <img src="https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white" />
        <img src="https://img.shields.io/badge/PYTHON-3776AB?style=for-the-badge&logo=python&logoColor=white" />
        <img src="https://img.shields.io/badge/TYPESCRIPT-007ACC?style=for-the-badge&logo=typescript&logoColor=white" />
        <img src="https://img.shields.io/badge/JAVASCRIPT-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />
        <img src="https://img.shields.io/badge/ANGULAR-DD0031?style=for-the-badge&logo=angular&logoColor=white" />
        <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" />
        <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" />
        <img src="https://img.shields.io/badge/BOOTSTRAP-563D7C?style=for-the-badge&logo=bootstrap&logoColor=white" />
      </p>
    </td>
    <td valign="top" width="50%">
      <h4>Backend, Bases de Datos & Herramientas</h4>
      <p>
        <img src="https://img.shields.io/badge/NODE.JS-43853D?style=for-the-badge&logo=node.js&logoColor=white" />
        <img src="https://img.shields.io/badge/NESTJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white" />
        <img src="https://img.shields.io/badge/POSTGRESQL-316192?style=for-the-badge&logo=postgresql&logoColor=white" />
        <img src="https://img.shields.io/badge/SUPABASE-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white" />
        <img src="https://img.shields.io/badge/MONGODB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white" />
        <img src="https://img.shields.io/badge/GIT-F05032?style=for-the-badge&logo=git&logoColor=white" />
        <img src="https://img.shields.io/badge/GITHUB-100000?style=for-the-badge&logo=github&logoColor=white" />
        <img src="https://img.shields.io/badge/VERCEL-000000?style=for-the-badge&logo=vercel&logoColor=white" />
        <img src="https://img.shields.io/badge/POSTMAN-FF6C37?style=for-the-badge&logo=postman&logoColor=white" />
      </p>
    </td>
  </tr>
</table>

---

### 💼 Proyectos Destacados

<details>
  <summary>🎬 <b>Cinemore</b> - Sistema Integral de Gestión y Venta de Entradas de Cine</summary>
  <br>
  Aplicación web Full Stack para la gestión de cartelera, venta de entradas, selección interactiva de butacas y administración operativa de un complejo de cines.<br><br>
  <b>Características clave:</b>
  <ul>
    <li>Cartelera dinámica, estrenos en preventa y propuestas de películas por usuarios</li>
    <li>Mapa de sala interactivo con estados de butacas y lista de espera con ventana de tiempo</li>
    <li>Candy bar, cupones de descuento, programa de fidelización por puntos y generación de tickets PDF con QR</li>
    <li>Notificaciones en tiempo real (Supabase Realtime), roles configurables y seguridad con políticas RLS</li>
  </ul>
  <b>Tecnologías:</b> <code>Angular</code> <code>TypeScript</code> <code>Signals</code> <code>Supabase</code> <code>PostgreSQL</code> <code>Vercel</code><br><br>
  🔗 <a href="https://tp1-programacion-iv-more-lucas.vercel.app" target="_blank">Ver demo en vivo</a> | 💻 <a href="https://github.com/lucasmartinmore/tp1_programacionIV_MoreLucas" target="_blank">Ver repositorio</a>
</details>

<details>
  <summary>🍔 <b>MorfiApp</b> - Red Social Gastronómica & Plataforma de Publicaciones</summary>
  <br>
  Aplicación web progresiva (PWA) Full Stack estilo red social para compartir reseñas, fotos y publicaciones gastronómicas, con panel de administración y métricas.<br><br>
  <b>Características clave:</b>
  <ul>
    <li>Autenticación segura con JWT, interceptores HTTP y control de acceso por roles (usuario / administrador)</li>
    <li>Feed paginado en cuadrícula, creación de publicaciones con subida de imágenes y sistema de comentarios</li>
    <li>Dashboard administrativo con alta/baja lógica de usuarios y gráficos estadísticos interactivos por rango de fechas</li>
    <li>Pipes y directivas personalizadas, junto con soporte instalable PWA</li>
  </ul>
  <b>Tecnologías:</b> <code>Angular</code> <code>TypeScript</code> <code>Node.js</code> <code>NestJS</code> <code>MongoDB</code> <code>Bootstrap</code> <code>Chart.js</code><br><br>
  🔗 <a href="https://tp2-programacion-iv-more-lucas-ocdb.vercel.app/" target="_blank">Ver demo en vivo</a> | 💻 <a href="https://github.com/lucasmartinmore" target="_blank">Ver repositorio</a>
</details>

---

### 📊 Estadísticas de GitHub

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=lucasmartinmore&layout=compact&theme=tokyonight&hide_border=true" alt="Lenguajes más usados" />
</p>

---

### 🎯 Actualmente

* 🔭 Buscando mi primera oportunidad profesional como **Desarrollador Full Stack / Frontend / Backend**
* 🌱 Profundizando en arquitecturas escalables con **Angular, NestJS y bases de datos SQL / NoSQL**
* 💬 Preguntame sobre desarrollo web con TypeScript, APIs REST o modelado de bases de datos
* ⚡ Dato curioso: Me gusta diseñar interfaces con identidad visual propia y cuidar tanto la experiencia del usuario como la seguridad del backend

---

<p align="center">
  💡 <b>¡Construyamos algo increíble juntos!</b>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/lucasmartinmore" target="_blank">
    <img src="https://img.shields.io/badge/CONECTAR%20EN%20LINKEDIN-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="Conectar en LinkedIn" />
  </a>
  <a href="mailto:lucasmoremartin@gmail.com">
    <img src="https://img.shields.io/badge/ENVIAR%20EMAIL-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Enviar Email" />
  </a>
</p>v
