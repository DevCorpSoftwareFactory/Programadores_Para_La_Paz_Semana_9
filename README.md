# 📚 Programadores Por La Paz - Semana 9

## 🎯 Servidores, Node.js, Express, Puertos, Logs y Estabilidad

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![Server](https://img.shields.io/badge/Servidor-FF5722?style=for-the-badge&logo=server&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

---

## 📖 Objetivo

Comprender cómo funciona un **servidor** para aplicaciones Node.js, conocer los **componentes básicos** de un entorno servidor, aprender a ejecutar servicios de forma controlada y aplicar medidas básicas de **seguridad y estabilidad**.

---

## 📁 Estructura del Proyecto

```
semana9/
├── 📄 preguntas-semana9.txt           # Respuestas de selección múltiple
├── 🖥️ server.js                       # Servidor con rutas / y /estado
├── 📄 ejecucion-servidor.txt          # Resultados de ejecución del servidor
├── 📄 componentes-servidor.txt        # Explicación de componentes del servidor
└── 📄 reflexion-semana9.txt           # Reflexión sobre estabilidad
```

---

## ✅ Contenido

### 📝 Preguntas de Selección Múltiple

| Pregunta | Tema | Respuesta |
|----------|------|-----------|
| 1 | ¿Qué es un servidor? | B - Sistema que ejecuta apps y responde solicitudes |
| 2 | Servidor escucha en un puerto | B - Espera solicitudes en una dirección específica |
| 3 | Elemento importante para estabilidad | B - Monitorear ejecución y registrar errores |
| 4 | ¿Qué son los logs? | A - Archivos que registran actividad y eventos |

### 🖥️ Servidor con Express

```javascript
app.get('/', (req, res) => {
  res.send('Servidor activo y funcionando');
});

app.get('/estado', (req, res) => {
  res.json({
    estado: "Servidor funcionando",
    servicio: "API comunitaria"
  });
});
```

### 🧪 Resultados de Pruebas

| Ruta | Método | Respuesta |
|------|--------|-----------|
| `/` | GET | `Servidor activo y funcionando` |
| `/estado` | GET | `{"estado":"Servidor funcionando","servicio":"API comunitaria"}` |

### 🤔 Reflexión

> *"Una plataforma digital comunitaria necesita servidores estables, seguros y bien documentados para proteger la participación y la confianza."*

---

## 🛠️ Herramientas Utilizadas

- **Node.js** - Entorno de ejecución de JavaScript
- **Express** - Framework para servidores web
- **Terminal** - Interfaz de línea de comandos
- **GitHub** - Repositorio remoto

---

## 👨‍💻 Autor

**Devin Polanco Romero**

Programa: *Programadores Por La Paz*

Universidad de Cartagena

---

## 📅 Fecha de Entrega

Semana 9 - Junio 2026

---

## 📚 Referencias

- [Node.js Documentation](https://nodejs.org/en/docs/)
- [Express Documentation](https://expressjs.com/)
- [Understanding Node.js Streams](https://nodejs.org/en/docs/guides/getting-started-guide)
