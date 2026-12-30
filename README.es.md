# iDO

[English](README.md) | [اردو](README.ur.md) | [हिन्दी](README.hi.md) | [العربية](README.ar.md) | **Español**

Una lista de tareas que parece una página de agenda de papel. Cada tarea tiene una prioridad y, si quieres, una fecha límite, y todo se queda en tu navegador.

**Demo:** https://ido-it.vercel.app/

## Funciones

- Marca cada tarea como urgente, pronto o cuando sea
- Pon una fecha límite con el selector propio. Las tareas vencidas se señalan
- Cambia entre todas, pendientes y hechas, o busca en la lista
- Reordena las tareas arrastrándolas con el ratón
- Deshaz un borrado durante unos segundos
- Quita de una vez todas las tareas terminadas
- Exporta la lista a un archivo `.json` e impórtala después. Al importar se añade a la lista actual
- Pulsa `/` para ir al campo de texto y `Esc` para cancelar una edición

## Hecho con

React 18, Vite, Tailwind CSS 3 y uuid.

## Ejecutarlo en local

```bash
npm install
npm run dev      # development server
npm run build    # production build
```

## Conviene saber

Las tareas se guardan en `localStorage` con la clave `ido-todos-v2`. No hay servidor, así que borrar los datos del navegador borra la lista. Expórtala antes si quieres conservarla.

## Contribuir y seguridad

Lee [CONTRIBUTING.md](CONTRIBUTING.md) y el [código de conducta](CODE_OF_CONDUCT.md) antes de abrir un pull request. Informa de los problemas de seguridad en privado, como se explica en [SECURITY.md](SECURITY.md).

## Licencia

Todos los derechos reservados. El código es público para que se pueda leer, pero no puedes copiarlo, modificarlo, redistribuirlo ni venderlo sin permiso por escrito. Consulta [LICENSE](LICENSE).
