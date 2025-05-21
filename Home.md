**Abstraktor** es una herramienta diseñada para asistir en la validación de implementaciones de protocolos distribuidos mediante la generación automática de abstracciones preservadoras de habilitación (EPAs). A diferencia de otras herramientas que solo detectan fallos de ejecución, **Abstraktor** apunta a identificar errores en la lógica de negocio de las implementaciones.

La solución se basa en cuatro componentes principales:

1. **Instrumentador**: Procesa el código fuente de la aplicación para generar un ejecutable capaz de exponer su estado interno.  
2. **Extensión de Mallory**: Un fork de la herramienta Mallory que realiza *fuzzing* eficiente sobre el ejecutable instrumentado y extrae su estado interno.  
3. **Generador de EPAs**: Construye y exporta abstracciones (EPAs) utilizando los datos recolectados durante la ejecución con Mallory.  
4. **Herramienta CLI**: Coordina y orquesta la interacción entre los distintos componentes para producir las abstracciones finales.

---

**Palabras clave:** Protocolos distribuidos, validación, herramientas de testing, abstracciones, Raft, EPAs, Mallory, verificación.

---

## Links de interés

- [Backlog](https://github.com/users/matias-gonz/projects/4/views/1)
- [Milestones](https://github.com/matias-gonz/abstraktor/milestones)
- [Drive](https://drive.google.com/drive/folders/1RMAZ4xDiI7FA4YWj0R4otMQ84-YWvyYE?usp=drive_link)
- [Registro de dedicacion](https://docs.google.com/spreadsheets/d/14Jm0B34t-XpfnGgxYpOpToRs3pIyKdl6HJpp6UHfc80)
- [Propuesta](https://drive.google.com/file/d/1sQWK2b2CPEyfuZVOCPqIq3V0gWXw7ZbD/view?usp=drive_link)

---

## Definition of Done

Un ítem del backlog se considera *done* cuando:

1. El código o la documentación asociada ha sido commiteada a la branch `main`.
2. En caso de código:
   - Debe compilar sin errores ni warnings críticos.
   - Si se agregaron tests automatizados, deben correr correctamente en CI.
   - Si se testeó manualmente, debe incluirse documentación clara del procedimiento y resultados esperados.
3. El item ha sido revisado por algún miembro del equipo.

