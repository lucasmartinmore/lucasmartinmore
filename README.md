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
