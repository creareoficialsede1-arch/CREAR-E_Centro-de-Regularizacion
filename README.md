<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>CREAR-E | Centro de Regularización</title>
  <style>
    :root {
      --azul-oscuro: #162B4E;
      --azul-boton: #2C4A7A;
      --naranja: #EE6C4D;
      --naranja-hover: #d8593b;
      --crema-tarjeta: #FCEFE6;
      --menta-tarjeta: #E3F2F1;
      --fondo-suave: #F8FAFC;
      --texto-oscuro: #162B4E;
      --texto-suave: #4A5568;
      --blanco: #FFFFFF;
      --borde: #CBD5E1;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Segoe UI', system-ui, -apple-system, sans-serif; }
    html { scroll-behavior: smooth; }
    body { background: var(--blanco); color: var(--texto-oscuro); line-height: 1.55; }

    /* HEADER */
    header {
      background: var(--azul-oscuro); color: var(--blanco); padding: 0.75rem 4%;
      display: flex; justify-content: space-between; align-items: center;
      position: sticky; top: 0; z-index: 100; flex-wrap: wrap; gap: 0.75rem;
      box-shadow: 0 2px 10px rgba(0,0,0,0.12);
    }
    .logo { font-size: 1.25rem; font-weight: 800; cursor: pointer; }
    nav { display: flex; gap: 1.1rem; font-size: 0.85rem; flex-wrap: wrap; }
    nav a { color: #CBD5E1; text-decoration: none; }
    nav a:hover { color: var(--naranja); }

    .accesos-nav { display: flex; gap: 0.45rem; align-items: center; flex-wrap: wrap; }
    .btn-nav { border: none; padding: 0.45rem 0.78rem; border-radius: 5px; font-size: 0.78rem; font-weight: 600; cursor: pointer; color: var(--blanco); }
    .btn-alumnos { background: var(--naranja); }
    .btn-docentes { background: #2B4C7E; }
    .btn-admin { background: #1F3A60; border: 1px solid rgba(255,255,255,0.25); }
    .btn-salir { background: #991B1B; }

    /* PORTADA */
    .hero { max-width: 1150px; margin: 0 auto; padding: 4rem 5% 2.2rem; display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; gap: 2rem; }
    .hero-texto { flex: 1; min-width: 280px; max-width: 580px; }
    .hero-texto h1 { font-size: 2.7rem; line-height: 1.15; font-weight: 800; margin-bottom: 1rem; }
    .texto-naranja { color: var(--naranja); }
    .texto-azul { color: var(--azul-oscuro); }
    .hero-texto p { color: var(--texto-suave); font-size: 1.05rem; margin-bottom: 1.6rem; }
    .hero-botones { display: flex; gap: 0.75rem; flex-wrap: wrap; }

    .btn-primario, .btn-whatsapp {
      background: var(--naranja); color: var(--blanco); text-decoration: none;
      padding: 0.72rem 1.25rem; border-radius: 6px; font-weight: 600; font-size: 0.9rem;
      border: none; cursor: pointer; display: inline-flex; align-items: center; justify-content: center; gap: 0.4rem;
    }
    .btn-primario:hover, .btn-whatsapp:hover { background: var(--naranja-hover); }
    .btn-sesion { background: var(--azul-boton); color: var(--blanco); border: none; padding: 0.72rem 1.25rem; border-radius: 6px; font-weight: 600; font-size: 0.9rem; cursor: pointer; }

    .hero-panel { flex: 0.75; min-width: 250px; background: var(--fondo-suave); border: 1px solid #E2E8F0; border-radius: 12px; padding: 1.6rem; }
    .hero-panel h3 { color: var(--azul-oscuro); margin-bottom: 0.3rem; }
    .hero-panel p { color: var(--texto-suave); font-size: 0.85rem; margin-bottom: 1rem; }

    .seccion { max-width: 1150px; margin: 0 auto; padding: 2.8rem 5%; }
    .seccion-fondo { background: var(--fondo-suave); border-top: 1px solid #E2E8F0; border-bottom: 1px solid #E2E8F0; }
    .titulo-seccion { font-size: 1.55rem; font-weight: 800; color: var(--azul-oscuro); margin-bottom: 1.1rem; }

    .grid-rutas { display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 1.1rem; }
    .tarjeta { padding: 1.4rem; border-radius: 10px; display: flex; gap: 0.9rem; cursor: pointer; }
    .tarjeta-musica { background: var(--crema-tarjeta); }
    .tarjeta-reg { background: var(--azul-oscuro); color: var(--blanco); }
    .tarjeta-reg p { color: #E2E8F0; }
    .tarjeta-adultos { background: var(--menta-tarjeta); }

    .grid-info { display: grid; grid-template-columns: repeat(auto-fit, minmax(290px, 1fr)); gap: 1.5rem; }
    .bloque-info { background: var(--blanco); padding: 1.6rem; border-radius: 10px; border: 1px solid #E2E8F0; }
    .bloque-info h2 { font-size: 1.25rem; color: var(--azul-oscuro); margin-bottom: 0.8rem; border-bottom: 3px solid var(--naranja); display: inline-block; padding-bottom: 0.25rem; }
    .bloque-info p, .bloque-info ul, .bloque-info ol { color: var(--texto-suave); font-size: 0.93rem; }
    .bloque-info ul, .bloque-info ol { padding-left: 1.2rem; }
    .bloque-info li { margin-bottom: 0.5rem; }

    /* PORTAL PRIVADO */
    #plataformaPrivada { display: none; max-width: 1280px; margin: 1.8rem auto 4rem; padding: 0 4%; }
    .cabecera-portal {
      background: var(--fondo-suave); border: 1px solid #E2E8F0; border-left: 6px solid var(--naranja);
      border-radius: 10px; padding: 1.3rem 1.5rem; margin-bottom: 1.3rem;
      display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 1rem;
    }

    .tabs { display: flex; gap: 0.45rem; flex-wrap: wrap; margin-bottom: 1.2rem; }
    .tab-btn { padding: 0.52rem 0.95rem; border: 1px solid var(--borde); background: var(--blanco); color: var(--azul-oscuro); border-radius: 7px; font-weight: 700; font-size: 0.83rem; cursor: pointer; }
    .tab-btn.activo { background: var(--azul-oscuro); color: var(--blanco); border-color: var(--azul-oscuro); }

    .grid-2 { display: grid; grid-template-columns: repeat(auto-fit, minmax(340px, 1fr)); gap: 1.3rem; }
    .grid-3 { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 1.1rem; }
    .card { background: var(--blanco); border: 1px solid #E2E8F0; border-radius: 10px; padding: 1.35rem; box-shadow: 0 3px 12px rgba(0,0,0,0.03); margin-bottom: 1.1rem; }
    .card h3 { color: var(--azul-oscuro); font-size: 1.08rem; margin-bottom: 0.85rem; }
    .card-header-flex { display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 0.6rem; margin-bottom: 0.8rem; }
    .card-header-flex h3 { margin: 0; }
    .acciones-lista { display: flex; gap: 0.45rem; align-items: center; flex-wrap: wrap; }

    .campo { margin-bottom: 0.7rem; text-align: left; }
    .campo label { display: block; font-size: 0.78rem; font-weight: 700; color: var(--azul-oscuro); margin-bottom: 0.22rem; }
    input, select, textarea { width: 100%; padding: 0.58rem 0.7rem; border: 1px solid var(--borde); border-radius: 6px; font-size: 0.87rem; background: var(--blanco); }
    textarea { min-height: 60px; resize: vertical; }
    .fila-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 0.6rem; }

    .pregunta-box { background: var(--fondo-suave); border: 1px solid #E2E8F0; border-radius: 8px; padding: 0.85rem; margin-bottom: 0.75rem; }
    .nivel-card { border: 1px solid #CBD5E1; border-radius: 10px; padding: 1rem; background: var(--blanco); margin-bottom: 1rem; }
    .nivel-card h4 { color: var(--azul-oscuro); font-size: 1.05rem; margin-bottom: 0.75rem; border-bottom: 2px solid var(--naranja); padding-bottom: 0.25rem; }
    .materia-card { border: 1px solid #DCE5F0; border-radius: 8px; padding: 0.8rem; background: #FAFCFF; }
    .materia-card h5 { color: var(--azul-oscuro); font-size: 0.92rem; margin-bottom: 0.5rem; display: flex; justify-content: space-between; align-items: center; }
    .sub-bloque { background: var(--fondo-suave); border: 1px solid #E2E8F0; border-radius: 6px; padding: 0.6rem; margin-top: 0.45rem; }
    .sub-bloque h6 { font-size: 0.78rem; color: var(--azul-boton); margin-bottom: 0.35rem; }

    table { width: 100%; border-collapse: collapse; font-size: 0.82rem; }
    th, td { padding: 0.55rem 0.45rem; border-bottom: 1px solid #E2E8F0; text-align: left; vertical-align: top; }
    th { background: var(--fondo-suave); color: var(--azul-oscuro); }
    .pass-code { font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace; background: #F1F5F9; padding: 0.16rem 0.42rem; border-radius: 4px; border: 1px solid #CBD5E1; font-size: 0.78rem; }

    .badge { display: inline-block; padding: 0.16rem 0.5rem; border-radius: 999px; font-size: 0.72rem; font-weight: 700; }
    .ok { background: #DCFCE7; color: #166534; }
    .warn { background: #FEF3C7; color: #92400E; }
    .off { background: #FEE2E2; color: #991B1B; }
    .info { background: #DBEAFE; color: #1E40AF; }

    .btn-mini { padding: 0.28rem 0.5rem; border: none; border-radius: 5px; font-size: 0.73rem; font-weight: 700; cursor: pointer; margin: 0.12rem; }
    .btn-gris { background: #E2E8F0; color: var(--azul-oscuro); }
    .btn-azul { background: var(--azul-boton); color: var(--blanco); }
    .btn-rojo { background: #FEE2E2; color: #991B1B; }
    .btn-verde { background: #16A34A; color: var(--blanco); }
    .btn-pdf { background: var(--naranja); color: var(--blanco); padding: 0.38rem 0.75rem; border: none; border-radius: 6px; font-size: 0.78rem; font-weight: 700; cursor: pointer; }
    .btn-pdf:hover { background: var(--naranja-hover); }

    /* CALENDARIO ESCOLAR VISUAL TIPO 2026-2027 */
    .cal-banner {
      background: linear-gradient(90deg, var(--azul-oscuro), #25467A);
      color: var(--blanco); padding: 1rem 1.25rem; border-radius: 10px;
      display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 0.75rem;
      margin-bottom: 1rem;
    }
    .grid-meses { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 0.9rem; }
    .mes-card { border: 1px solid #CBD5E1; border-radius: 8px; overflow: hidden; background: var(--blanco); }
    .mes-header { background: #1E3A5F; color: var(--blanco); padding: 0.4rem 0.65rem; font-weight: 800; font-size: 0.85rem; display: flex; justify-content: space-between; }
    .mes-dias-sem { display: grid; grid-template-columns: repeat(7, 1fr); background: #E2E8F0; font-size: 0.68rem; font-weight: 700; text-align: center; padding: 0.2rem 0; color: var(--azul-oscuro); }
    .mes-grid { display: grid; grid-template-columns: repeat(7, 1fr); gap: 2px; padding: 0.35rem; font-size: 0.75rem; text-align: center; }
    .dia-celda { height: 26px; display: flex; align-items: center; justify-content: center; border-radius: 4px; font-weight: 600; }
    .dia-celda.editable:hover { outline: 2px solid var(--naranja); cursor: pointer; }
    .cal-inicio { background: #1E3A8A; color: #fff; font-weight: 800; }
    .cal-fin { background: #0F172A; color: #fff; font-weight: 800; }
    .cal-suspension { background: #111827; color: #fff; border-radius: 999px; }
    .cal-festivo { background: #DC2626; color: #fff; font-weight: 800; }
    .cal-vacaciones { background: #9CA3AF; color: #111827; font-weight: 700; }
    .cal-receso { background: #16A34A; color: #fff; }
    .cal-evaluacion { background: #0284C7; color: #fff; }
    .cal-conmemorativo { border: 2px solid var(--azul-oscuro); }

    .leyenda-cal { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 0.55rem; margin-top: 1rem; font-size: 0.8rem; }
    .leyenda-item { display: flex; align-items: center; gap: 0.5rem; }
    .muestra-color { width: 16px; height: 16px; border-radius: 4px; flex-shrink: 0; border: 1px solid #475569; }

    .reloj { font-weight: 800; color: var(--naranja); background: #FFF7ED; border: 1px solid #FED7AA; padding: 0.35rem 0.75rem; border-radius: 999px; font-size: 0.88rem; }
    .resultado-box { background: #EFF6FF; border: 1px solid #BFDBFE; border-radius: 10px; padding: 1.1rem; margin-top: 1rem; }

    /* MODAL */
    .modal-fondo { display: none; position: fixed; inset: 0; background: rgba(22, 43, 78, 0.72); justify-content: center; align-items: center; z-index: 200; padding: 1rem; }
    .modal-caja { background: var(--blanco); width: 100%; max-width: 440px; border-radius: 12px; padding: 1.8rem; position: relative; text-align: center; }
    .cerrar { position: absolute; top: 0.7rem; right: 1rem; font-size: 1.5rem; cursor: pointer; color: var(--texto-suave); }
    .roles-selector { display: flex; gap: 0.4rem; margin: 0.9rem 0; }
    .rol-btn { flex: 1; padding: 0.45rem; border: 1px solid var(--borde); background: #F1F5F9; border-radius: 6px; font-weight: 700; font-size: 0.8rem; cursor: pointer; }
    .rol-btn.activo { background: var(--azul-oscuro); color: var(--blanco); border-color: var(--azul-oscuro); }
    .demo-hint { margin-top: 0.9rem; padding: 0.7rem; background: var(--fondo-suave); border: 1px dashed var(--borde); border-radius: 8px; font-size: 0.75rem; text-align: left; color: var(--texto-suave); }

    footer { background: var(--azul-oscuro); color: var(--blanco); text-align: center; padding: 1.6rem 5%; font-size: 0.88rem; }
    @media (max-width: 850px) { nav { display: none; } .fila-2 { grid-template-columns: 1fr; } }
  </style>
</head>
<body>

  <header>
    <div class="logo" onclick="irInicio()">CREAR-E</div>
    <nav id="navPublico">
      <a href="#inicio">Inicio</a>
      <a href="#rutas">Nuestras Rutas</a>
      <a href="#historia">Historia</a>
      <a href="#metodo">Método</a>
      <a href="#contacto">Contacto</a>
    </nav>
    <div class="accesos-nav" id="navPublicoBtns">
      <button class="btn-nav btn-alumnos" onclick="abrirModal('Alumno')">Portal Alumnos</button>
      <button class="btn-nav btn-docentes" onclick="abrirModal('Docente')">Docentes</button>
      <button class="btn-nav btn-admin" onclick="abrirModal('Admin')">Administración</button>
    </div>
    <div class="accesos-nav" id="navPrivadoBtns" style="display:none;">
      <span id="navUserLabel" style="font-size:0.82rem; font-weight:700;"></span>
      <button class="btn-nav btn-salir" onclick="cerrarSesion()">Cerrar sesión</button>
    </div>
  </header>

  <!-- CONTENIDO PÚBLICO -->
  <div id="contenidoPublico">
    <main class="hero" id="inicio">
      <div class="hero-texto">
        <h1><span class="texto-naranja">Aprende a tu ritmo,</span><br><span class="texto-azul">sin pena ni presión</span></h1>
        <p>Centro de Regularización en línea con rutas independientes de música, regularizaciones y estimulación para adultos mayores.</p>
        <div class="hero-botones">
          <a href="https://wa.me/522212818357?text=Hola,%20me%20interesa%20agendar%20una%20clase%20en%20CREAR-E" target="_blank" class="btn-whatsapp">💬 Agendar por WhatsApp</a>
          <button class="btn-sesion" onclick="abrirModal('Alumno')">Iniciar Sesión</button>
        </div>
      </div>
      <div class="hero-panel">
        <h3>Acceso a tu Cuenta</h3>
        <p>Ingreso por usuario y contraseña asignados por Administración.</p>
        <button class="btn-primario" style="width:100%;" onclick="abrirModal('Alumno')">Ingresar a mi cuenta</button>
      </div>
    </main>

    <section class="seccion" id="rutas">
      <h2 class="titulo-seccion">Nuestras 3 Rutas</h2>
      <div class="grid-rutas">
        <div class="tarjeta tarjeta-musica" onclick="abrirModal('Alumno')">
          <div style="font-size:1.8rem;">🎵</div>
          <div><h3>Música</h3><p>Guitarra, Ukelele, Canto, Infantil y Adultos mayores.</p></div>
        </div>
        <div class="tarjeta tarjeta-reg" onclick="abrirModal('Alumno')">
          <div style="font-size:1.8rem;">📚</div>
          <div><h3>Regularizaciones</h3><p>Primaria, Secundaria y Preparatoria.</p></div>
        </div>
        <div class="tarjeta tarjeta-adultos" onclick="abrirModal('Alumno')">
          <div style="font-size:1.8rem;">🧠</div>
          <div><h3>Adultos Mayores</h3><p>Estimulación y memoria con dinámicas respetuosas.</p></div>
        </div>
      </div>
    </section>

    <div class="seccion-fondo" id="historia">
      <section class="seccion">
        <div class="grid-info">
          <article class="bloque-info">
            <h2>¿Nuestra historia?</h2>
            <p><strong>CREAR-E</strong> nació como un <strong>Centro de Regularización</strong> enfocado en resolver un problema cotidiano en el estudio: el desfase de contenidos, la falta de orden y la mezcla de actividades que dificultan el avance real. Desde su origen, el centro apostó por separar con claridad <strong>Música</strong>, <strong>Regularizaciones</strong> y <strong>Adultos mayores</strong>, manteniendo cada línea con su propio enfoque y ritmo.</p>
          </article>
          <article class="bloque-info">
            <h2>Objetivos</h2>
            <ul>
              <li>Brindar acompañamiento académico y formativo estructurado según el nivel y la necesidad de cada estudiante.</li>
              <li>Mantener rutas independientes para evitar que la formación artística, el refuerzo escolar y la estimulación cognitiva se diluyan entre sí.</li>
              <li>Facilitar el seguimiento continuo mediante una plataforma con accesos diferenciados para alumnos, docentes y administración.</li>
              <li>Fomentar la autonomía, la confianza y el repaso ordenado a través de materiales y grabaciones disponibles.</li>
            </ul>
          </article>
          <article class="bloque-info" id="metodo">
            <h2>Método de enseñanza</h2>
            <ol>
              <li><strong>Diagnóstico y ubicación:</strong> Identificar el punto de partida del alumno y asignarlo a su ruta correspondiente.</li>
              <li><strong>Práctica guiada:</strong> Explicación directa, ejercicios aplicables y resolución de dudas sin saturar con tareas desconectadas.</li>
              <li><strong>Pausa y consolidación:</strong> Espacios breves para asimilar conceptos y reforzar la atención.</li>
              <li><strong>Seguimiento y grabación:</strong> Registro de avances y respaldo de clases para repasar cuando se requiera.</li>
            </ol>
          </article>
          <article class="bloque-info" id="contacto">
            <h2>Contacto</h2>
            <ul>
              <li><strong>Atención y orientación:</strong> Canal directo por <a href="https://wa.me/522212818357?text=Hola,%20solicito%20informes%20sobre%20CREAR-E" target="_blank" style="color:var(--naranja); font-weight:700; text-decoration:none;">WhatsApp (221 281 8357)</a>.</li>
              <li><strong>Acceso a plataforma:</strong> Portales independientes para <strong>Alumnos</strong>, <strong>Docentes</strong> y <strong>Administración</strong>.</li>
              <li><strong>Disponibilidad:</strong> Modalidad en línea con horarios programados según cada grupo.</li>
            </ul>
          </article>
        </div>
      </section>
    </div>
  </div>

  <!-- PLATAFORMA PRIVADA -->
  <section id="plataformaPrivada">
    <div class="cabecera-portal">
      <div>
        <h2 id="portalTitulo" style="color:var(--azul-oscuro);">Portal CREAR-E</h2>
        <p id="portalSubtitulo" style="color:var(--texto-suave); font-size:0.88rem;"></p>
      </div>
      <button class="btn-nav btn-salir" onclick="cerrarSesion()">Salir</button>
    </div>

    <div class="tabs" id="tabsPortal"></div>

    <!-- TAB: CUENTAS (ADMIN, DOCENTES Y ALUMNOS) -->
    <div id="tabCuentas" class="tab-panel" style="display:none;">
      <div class="grid-3">
        <div class="card">
          <h3>Crear Cuenta de Administrador</h3>
          <form onsubmit="crearCuentaRol(event, 'Admin')">
            <div class="campo"><label>Nombre completo</label><input type="text" id="adNombre" required></div>
            <div class="campo"><label>Usuario</label><input type="text" id="adUser" required></div>
            <div class="campo"><label>Contraseña</label><input type="text" id="adPass" required></div>
            <button type="submit" class="btn-primario" style="width:100%;">Registrar Administrador</button>
          </form>
          <p id="msgAdmin" style="margin-top:0.5rem; font-size:0.82rem; font-weight:700; color:var(--azul-boton);"></p>
        </div>

        <div class="card">
          <h3>Crear Cuenta de Docente</h3>
          <form onsubmit="crearCuentaRol(event, 'Docente')">
            <div class="campo"><label>Nombre completo</label><input type="text" id="dNombre" required></div>
            <div class="campo"><label>Usuario</label><input type="text" id="dUser" required></div>
            <div class="campo"><label>Contraseña</label><input type="text" id="dPass" required></div>
            <button type="submit" class="btn-primario" style="width:100%;">Registrar Docente</button>
          </form>
          <p id="msgDocente" style="margin-top:0.5rem; font-size:0.82rem; font-weight:700; color:var(--azul-boton);"></p>
        </div>

        <div class="card">
          <h3>Crear Cuenta de Alumno</h3>
          <form onsubmit="crearCuentaRol(event, 'Alumno')">
            <div class="campo"><label>Nombre completo</label><input type="text" id="aNombre" required></div>
            <div class="campo"><label>Usuario</label><input type="text" id="aUser" required></div>
            <div class="campo"><label>Contraseña</label><input type="text" id="aPass" required></div>
            <button type="submit" class="btn-primario" style="width:100%;">Registrar Alumno</button>
          </form>
          <p id="msgAlumno" style="margin-top:0.5rem; font-size:0.82rem; font-weight:700; color:var(--azul-boton);"></p>
        </div>
      </div>

      <div class="card">
        <div class="card-header-flex">
          <h3>Lista completa de Administradores</h3>
          <div class="acciones-lista">
            <button type="button" class="btn-mini btn-gris" onclick="toggleMostrarTodasPass('Admin')">Mostrar/Ocultar claves</button>
            <button type="button" class="btn-pdf" onclick="descargarListaPDF('Admin')">⬇ Descargar PDF</button>
          </div>
        </div>
        <div style="overflow-x:auto;"><table><thead><tr><th>Administrador</th><th>Usuario</th><th>Contraseña</th><th>Estado</th><th>Acciones</th></tr></thead><tbody id="tbodyAdminsList"></tbody></table></div>
      </div>

      <div class="card">
        <div class="card-header-flex">
          <h3>Lista completa de Docentes</h3>
          <div class="acciones-lista">
            <button type="button" class="btn-mini btn-gris" onclick="toggleMostrarTodasPass('Docente')">Mostrar/Ocultar claves</button>
            <button type="button" class="btn-pdf" onclick="descargarListaPDF('Docente')">⬇ Descargar PDF</button>
          </div>
        </div>
        <div style="overflow-x:auto;"><table><thead><tr><th>Docente</th><th>Usuario</th><th>Contraseña</th><th>Estado</th><th>Acciones</th></tr></thead><tbody id="tbodyDocentesList"></tbody></table></div>
      </div>

      <div class="card">
        <div class="card-header-flex">
          <h3>Lista completa de Alumnos</h3>
          <div class="acciones-lista">
            <select id="filtroAreaAlumnos" style="max-width:220px;" onchange="renderAlumnosPorArea()"></select>
            <button type="button" class="btn-mini btn-gris" onclick="toggleMostrarTodasPass('Alumno')">Mostrar/Ocultar claves</button>
            <button type="button" class="btn-pdf" onclick="descargarListaPDF('Alumno')">⬇ Descargar PDF</button>
          </div>
        </div>
        <div style="overflow-x:auto;"><table><thead><tr><th>Alumno</th><th>Usuario</th><th>Contraseña</th><th>Estado</th><th>Acciones</th></tr></thead><tbody id="tbodyAlumnosArea"></tbody></table></div>
      </div>
    </div>

    <!-- TAB: POR NIVEL (MATERIAS EN REGULARIZACIÓN + GRABACIONES Y MATERIAL DIVIDIDOS) -->
    <div id="tabPorNivel" class="tab-panel" style="display:none;">
      <div class="card" id="cardCargaNivel">
        <h3>Subir Clase Grabada o Material Didáctico</h3>
        <div class="grid-2">
          <form onsubmit="subirGrabacionNivel(event)" class="pregunta-box" style="margin:0;">
            <h4 style="color:var(--azul-oscuro); margin-bottom:0.5rem;">🎥 Nueva Clase Grabada</h4>
            <div class="fila-2">
              <div class="campo"><label>Nivel</label><select id="gnNivel" class="select-especialidad" onchange="actualizarSelectMaterias('gnNivel','gnMateria')"></select></div>
              <div class="campo"><label>Materia</label><select id="gnMateria"></select></div>
            </div>
            <div class="fila-2">
              <div class="campo"><label>Título</label><input type="text" id="gnTitulo" required></div>
              <div class="campo"><label>Fecha</label><input type="date" id="gnFecha" required></div>
            </div>
            <div class="campo"><label>Enlace de grabación</label><input type="url" id="gnUrl" placeholder="https://..." required></div>
            <div class="campo"><label>Notas</label><textarea id="gnNotas"></textarea></div>
            <button type="submit" class="btn-primario" style="width:100%;">Publicar grabación</button>
          </form>

          <form onsubmit="subirMaterialNivel(event)" class="pregunta-box" style="margin:0;">
            <h4 style="color:var(--azul-oscuro); margin-bottom:0.5rem;">📄 Nuevo Material Didáctico</h4>
            <div class="fila-2">
              <div class="campo"><label>Nivel</label><select id="mnNivel" class="select-especialidad" onchange="actualizarSelectMaterias('mnNivel','mnMateria')"></select></div>
              <div class="campo"><label>Materia</label><select id="mnMateria"></select></div>
            </div>
            <div class="fila-2">
              <div class="campo"><label>Título</label><input type="text" id="mnTitulo" required></div>
              <div class="campo"><label>Archivo (PDF, imagen, doc)</label><input type="file" id="mnArchivo" accept=".pdf,image/*,.doc,.docx,.ppt,.pptx" required></div>
            </div>
            <div class="campo"><label>Descripción</label><input type="text" id="mnDesc" placeholder="Indicaciones para el alumno"></div>
            <button type="submit" class="btn-primario" style="width:100%;">Subir material</button>
            <p id="msgMatNivel" style="margin-top:0.45rem; font-size:0.8rem; font-weight:700; color:var(--azul-boton);"></p>
          </form>
        </div>
      </div>

      <div class="card">
        <div style="display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:0.6rem; margin-bottom:0.8rem;">
          <h3 style="margin:0;">Apartados por Nivel y Materia</h3>
          <select id="filtroNivelVista" style="max-width:290px;" onchange="renderPorNivel()">
            <option value="Todos">Todos los niveles</option>
          </select>
        </div>
        <div id="gridNiveles"></div>
      </div>
    </div>

    <!-- TAB: ASISTENCIA -->
    <div id="tabAsistencia" class="tab-panel" style="display:none;">
      <div class="grid-2">
        <div class="card" id="cardPasarLista">
          <h3>Registro de Asistencia ("Ya estoy en clase")</h3>
          <div class="fila-2">
            <div class="campo"><label>Fecha de clase</label><input type="date" id="asFecha" required></div>
            <div class="campo"><label>Grupo / Nivel</label><select id="asGrupo" onchange="cargarAlumnosAsistencia()"></select></div>
          </div>
          <div style="overflow-x:auto; margin-top:0.8rem;">
            <table><thead><tr><th>Alumno</th><th>Asistencia</th></tr></thead><tbody id="tbodyPasarLista"></tbody></table>
          </div>
          <button type="button" class="btn-verde" style="width:100%; margin-top:0.8rem; padding:0.65rem;" onclick="guardarAsistencia()">✓ Registrar Asistencia de Hoy</button>
          <p id="msgAsistencia" style="margin-top:0.5rem; font-size:0.82rem; font-weight:700; color:#166534;"></p>
        </div>
        <div class="card">
          <h3>Historial / Reporte de Asistencia</h3>
          <div style="overflow-x:auto;"><table><thead><tr><th>Fecha</th><th>Grupo</th><th>Alumno</th><th>Estado</th></tr></thead><tbody id="tbodyHistorialAsistencia"></tbody></table></div>
        </div>
      </div>
    </div>

    <!-- TAB: HORARIOS -->
    <div id="tabHorarios" class="tab-panel" style="display:none;">
      <div class="grid-2">
        <div class="card" id="cardAsignarHorario">
          <h3>Asignar / Editar Horario de Docente</h3>
          <form onsubmit="guardarHorario(event)">
            <div class="campo"><label>Docente</label><select id="hDocente"></select></div>
            <div class="fila-2">
              <div class="campo"><label>Días</label><input type="text" id="hDias" placeholder="Lun, Mié, Vie" required></div>
              <div class="campo"><label>Franja horaria</label><input type="text" id="hHora" placeholder="16:00 - 19:00" required></div>
            </div>
            <div class="campo"><label>Grupo / Notas</label><input type="text" id="hGrupo" placeholder="Regularización (Secundaria)"></div>
            <button type="submit" class="btn-primario" style="width:100%;">Guardar horario</button>
          </form>
        </div>
        <div class="card">
          <h3 id="tituloHorarios">Horarios de cursos</h3>
          <div style="overflow-x:auto;"><table><thead><tr><th>Docente</th><th>Nivel</th><th>Días</th><th>Horario</th><th>Grupo</th></tr></thead><tbody id="tbodyHorarios"></tbody></table></div>
        </div>
      </div>
    </div>

    <!-- TAB: CALENDARIO ESCOLAR ANUAL -->
    <div id="tabCalendario" class="tab-panel" style="display:none;">
      <div class="card">
        <div class="cal-banner">
          <div>
            <h3 style="color:#fff; margin:0;">Calendario Escolar 2026–2027 · CREAR-E</h3>
            <small style="opacity:0.9;">Edición libre para Administración · Sin firma</small>
          </div>
          <div id="controlesCalAdmin" style="display:none; gap:0.5rem; align-items:center; flex-wrap:wrap;">
            <select id="pincelTipo" style="width:auto; font-size:0.8rem; padding:0.35rem 0.6rem;">
              <option value="normal">Actividad normal</option>
              <option value="inicio">Inicio de curso</option>
              <option value="fin">Fin de curso</option>
              <option value="suspension">Suspensión de labores</option>
              <option value="festivo">Día festivo</option>
              <option value="vacaciones">Vacaciones</option>
              <option value="receso">Receso de cursos</option>
              <option value="evaluacion">Evaluación / Diagnóstico</option>
              <option value="conmemorativo">Día conmemorativo</option>
            </select>
            <button type="button" class="btn-nav btn-alumnos" onclick="publicarCalendario()">Publicar calendario</button>
            <span id="estadoCalBadge" class="badge ok">Publicado</span>
          </div>
        </div>
        <div class="grid-meses" id="gridCalendarioAnual"></div>
        <div class="leyenda-cal">
          <div class="leyenda-item"><span class="muestra-color" style="background:#1E3A8A;"></span> Inicio de curso 2026–2027</div>
          <div class="leyenda-item"><span class="muestra-color" style="background:#0F172A;"></span> Fin de curso 2026–2027</div>
          <div class="leyenda-item"><span class="muestra-color" style="background:#111827; border-radius:999px;"></span> Suspensión de labores</div>
          <div class="leyenda-item"><span class="muestra-color" style="background:#DC2626;"></span> Día festivo</div>
          <div class="leyenda-item"><span class="muestra-color" style="background:#9CA3AF;"></span> Vacaciones</div>
          <div class="leyenda-item"><span class="muestra-color" style="background:#16A34A;"></span> Receso de cursos</div>
          <div class="leyenda-item"><span class="muestra-color" style="background:#0284C7;"></span> Evaluación / Diagnóstico</div>
          <div class="leyenda-item"><span class="muestra-color" style="background:#fff; border:2px solid #162B4E;"></span> Día conmemorativo</div>
        </div>
      </div>
    </div>

    <!-- TAB: CONSTRUCTOR FORMULARIOS / EXÁMENES -->
    <div id="tabConstructor" class="tab-panel" style="display:none;">
      <div class="grid-2">
        <div class="card">
          <h3>Crear Diagnóstico o Examen</h3>
          <form onsubmit="guardarFormulario(event)">
            <div class="campo"><label>Título</label><input type="text" id="fTitulo" required></div>
            <div class="fila-2">
              <div class="campo"><label>Tipo</label><select id="fTipo" onchange="actualizarReglasTipo()"><option value="Diagnóstico">Diagnóstico</option><option value="Examen">Examen (Solo Regularización)</option></select></div>
              <div class="campo"><label>Nivel</label><select id="fRuta" class="select-especialidad" onchange="actualizarReglasTipo()"></select></div>
            </div>
            <div class="fila-2">
              <div class="campo"><label>Tiempo límite (min, 0 = sin límite)</label><input type="number" id="fTiempo" min="0" value="15" required></div>
              <div class="campo"><label>Estado</label><select id="fEstado"><option value="Publicado">Publicado</option><option value="Borrador">Borrador</option><option value="Cerrado">Cerrado</option></select></div>
            </div>
            <div class="campo">
              <label>Preguntas y Respuestas Correctas</label>
              <div id="listaPreguntasDraft"></div>
              <button type="button" class="btn-mini btn-azul" onclick="agregarPreguntaDraft()">+ Agregar pregunta</button>
            </div>
            <p id="msgForm" style="font-size:0.82rem; color:#991B1B; font-weight:700; margin-bottom:0.5rem;"></p>
            <button type="submit" class="btn-primario" style="width:100%;">Guardar formulario</button>
          </form>
        </div>
        <div class="card">
          <h3>Control de Formularios</h3>
          <div style="overflow-x:auto;"><table><thead><tr><th>Formulario</th><th>Nivel / Tipo</th><th>Tiempo</th><th>Estado</th><th>Control</th></tr></thead><tbody id="tbodyForms"></tbody></table></div>
        </div>
      </div>
      <div class="card">
        <h3>Historial General de Entregas y Calificaciones</h3>
        <div style="overflow-x:auto;"><table><thead><tr><th>Alumno</th><th>Formulario</th><th>Nivel</th><th>Calificación</th><th>Tiempo</th><th>Fecha</th></tr></thead><tbody id="tbodyEntregas"></tbody></table></div>
      </div>
    </div>

    <!-- TAB: ALUMNO -->
    <div id="tabAlumnoEval" class="tab-panel" style="display:none;">
      <div class="card"><h3>Formularios disponibles</h3><div id="listaFormsAlumno"></div></div>
      <div class="card" id="areaResolucion" style="display:none;">
        <div style="display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:0.5rem; margin-bottom:1rem;">
          <h3 id="resTitulo" style="margin:0;"></h3><span class="reloj" id="relojForm">Sin límite</span>
        </div>
        <form id="formResolver" onsubmit="enviarResolucion(event)"></form>
        <div id="resultadoEntrega"></div>
      </div>
      <div class="card"><h3>Mis Calificaciones</h3><div style="overflow-x:auto;"><table><thead><tr><th>Formulario</th><th>Tipo</th><th>Calificación</th><th>Tiempo usado</th><th>Fecha</th></tr></thead><tbody id="tbodyMisCalif"></tbody></table></div></div>
    </div>
  </section>

  <footer><p><strong>CREAR-E</strong> — Centro de Regularización · WhatsApp: 221 281 8357</p></footer>

  <!-- MODAL EDITAR ALUMNO -->
  <div class="modal-fondo" id="modalEditarAlumno">
    <div class="modal-caja">
      <span class="cerrar" onclick="cerrarModalAlumno()">&times;</span>
      <h3 style="color:var(--azul-oscuro); margin-bottom:0.8rem;">Editar Alumno</h3>
      <form onsubmit="guardarEdicionAlumno(event)">
        <input type="hidden" id="editId">
        <div class="campo"><label>Nombre completo</label><input type="text" id="editNombre" required></div>
        <div class="campo"><label>Usuario</label><input type="text" id="editUsuario" required></div>
        <div class="campo">
          <label>Estado</label>
          <select id="editActiva"><option value="true">Activo</option><option value="false">Suspendido</option></select>
        </div>
        <div class="campo"><label>Nueva contraseña (opcional)</label><input type="text" id="editPass" placeholder="Dejar vacío para mantener"></div>
        <button type="submit" class="btn-primario" style="width:100%;">Guardar cambios</button>
      </form>
    </div>
  </div>

  <!-- MODAL LOGIN -->
  <div class="modal-fondo" id="modalLogin">
    <div class="modal-caja">
      <span class="cerrar" onclick="cerrarModal()">&times;</span>
      <h2 style="color:var(--azul-oscuro);">Acceso a CREAR-E</h2>
      <div class="roles-selector">
        <button type="button" class="rol-btn" id="rolBtnAlumno" onclick="selRol('Alumno')">Alumno</button>
        <button type="button" class="rol-btn" id="rolBtnDocente" onclick="selRol('Docente')">Docente</button>
        <button type="button" class="rol-btn" id="rolBtnAdmin" onclick="selRol('Admin')">Admin</button>
      </div>
      <form onsubmit="loginUsuario(event)">
        <div class="campo"><label>Usuario</label><input type="text" id="loginUser" required></div>
        <div class="campo"><label>Contraseña</label><input type="password" id="loginPass" required></div>
        <button type="submit" class="btn-primario" style="width:100%;">Entrar como <span id="loginRolTxt">Alumno</span></button>
      </form>
      <p id="loginError" style="color:#B91C1C; font-size:0.83rem; font-weight:700; margin-top:0.7rem;"></p>
      <div class="demo-hint"><strong>Pruebas:</strong> Admin: <code>admin.creare</code> / <code>crear2026</code> · Docente: <code>profe.reg</code> / <code>reg123</code> · Alumno: <code>alumno.reg</code> / <code>alu123</code></div>
    </div>
  </div>

  <script>
    const ESPECIALIDADES = [
      'Regularización (Primaria)',
      'Regularización (Secundaria)',
      'Regularización (Preparatoria)',
      'Musica (Guitarra)',
      'Musica (Ukelele)',
      'Musica (Canto)',
      'Musica (Infantil)',
      'Musica (Adultos mayores)'
    ];

    const MATERIAS_POR_NIVEL = {
      'Regularización (Primaria)': ['Matemáticas', 'Ciencias Naturales', 'Biología', 'Lenguaje', 'Inglés', 'Formación Cívica y Ética'],
      'Regularización (Secundaria)': ['Matemáticas', 'Física', 'Biología/Química', 'Español', 'Inglés', 'Historia', 'Formación Cívica y Ética', 'Comunicación'],
      'Regularización (Preparatoria)': ['Matemáticas', 'Física', 'Biología/Química', 'Español', 'Inglés', 'Historia', 'Humanidades', 'Comunicación']
    };

    const K_CUENTAS = 'creare_v9_cuentas';
    const K_FORMS = 'creare_v9_forms';
    const K_ENTREGAS = 'creare_v9_entregas';
    const K_HORARIOS = 'creare_v9_horarios';
    const K_CAL_MAP = 'creare_v9_cal_map';
    const K_CAL_PUB = 'creare_v9_cal_pub';
    const K_GRAB = 'creare_v9_grabaciones';
    const K_MAT = 'creare_v9_materiales';
    const K_ASISTENCIA = 'creare_v9_asistencia';

    let rolLogin = 'Alumno', sesion = null, draftPreguntas = [], formActivoId = null, timerInterval = null, segundosRestantes = 0, segundosTranscurridos = 0;
    const passVisibles = new Set();
    const rolPassVisibleGlobal = { Admin: true, Docente: true, Alumno: true };

    const mesesCiclo = [
      { y: 2026, m: 7, nombre: 'Agosto 2026' }, { y: 2026, m: 8, nombre: 'Septiembre 2026' },
      { y: 2026, m: 9, nombre: 'Octubre 2026' }, { y: 2026, m: 10, nombre: 'Noviembre 2026' },
      { y: 2026, m: 11, nombre: 'Diciembre 2026' }, { y: 2027, m: 0, nombre: 'Enero 2027' },
      { y: 2027, m: 1, nombre: 'Febrero 2027' }, { y: 2027, m: 2, nombre: 'Marzo 2027' },
      { y: 2027, m: 3, nombre: 'Abril 2027' }, { y: 2027, m: 4, nombre: 'Mayo 2027' },
      { y: 2027, m: 5, nombre: 'Junio 2027' }, { y: 2027, m: 6, nombre: 'Julio 2027' }
    ];

    const seedCalendarioMapa = {
      '2026-08-17': 'inicio', '2026-09-16': 'festivo', '2026-11-16': 'suspension',
      '2026-12-21': 'vacaciones', '2026-12-22': 'vacaciones', '2026-12-23': 'vacaciones',
      '2026-12-24': 'vacaciones', '2026-12-25': 'festivo', '2027-01-01': 'festivo',
      '2027-02-01': 'suspension', '2027-03-15': 'suspension', '2027-04-12': 'receso',
      '2027-05-01': 'festivo', '2027-05-05': 'conmemorativo', '2027-06-25': 'fin'
    };

    const seedCuentas = [
      { id: 1, nombre: 'Dirección CREAR-E', usuario: 'admin.creare', pass: btoa('crear2026'), rol: 'Admin', activa: true },
      { id: 2, nombre: 'Docente Secundaria', usuario: 'profe.reg', pass: btoa('reg123'), rol: 'Docente', activa: true },
      { id: 3, nombre: 'Docente Guitarra', usuario: 'profe.musica', pass: btoa('mus123'), rol: 'Docente', activa: true },
      { id: 4, nombre: 'Alumno Secundaria', usuario: 'alumno.reg', pass: btoa('alu123'), rol: 'Alumno', activa: true },
      { id: 5, nombre: 'Alumno Guitarra', usuario: 'alumno.mus', pass: btoa('mus123'), rol: 'Alumno', activa: true }
    ];

    const seedHorarios = [
      { docenteUsuario: 'profe.reg', docenteNombre: 'Docente Secundaria', ruta: 'Regularización (Secundaria)', dias: 'Lun, Mié, Vie', hora: '16:00 - 19:00', grupo: 'Regularización (Secundaria)' },
      { docenteUsuario: 'profe.musica', docenteNombre: 'Docente Guitarra', ruta: 'Musica (Guitarra)', dias: 'Mar, Jue', hora: '15:00 - 18:00', grupo: 'Musica (Guitarra)' }
    ];

    const seedGrab = [
      { id: 1, titulo: 'Ecuaciones lineales desde cero', fecha: '2026-11-18', ruta: 'Regularización (Secundaria)', materia: 'Matemáticas', url: 'https://www.youtube.com', notas: 'Repaso de despejes', autor: 'profe.reg' }
    ];

    const seedForms = [
      {
        id: 101, titulo: 'Diagnóstico Inicial de Secundaria', tipo: 'Diagnóstico', ruta: 'Regularización (Secundaria)',
        tiempoMin: 10, estado: 'Publicado', creador: 'admin.creare',
        preguntas: [
          { texto: '¿Cuánto es 3/4 + 1/4?', tipo: 'corta', correcta: '1', puntos: 5 },
          { texto: '¿Qué operación deshace una multiplicación?', tipo: 'opcion', opciones: ['División', 'Suma', 'Potencia'], correcta: 'División', puntos: 5 }
        ]
      }
    ];

    const seedAsistencia = [
      { fecha: '2026-11-18', grupo: 'Regularización (Secundaria)', alumno: 'alumno.reg', estado: 'Asistencia', docente: 'profe.reg' }
    ];

    const getD = (k, s) => { const r = localStorage.getItem(k); if (!r) { localStorage.setItem(k, JSON.stringify(s)); return JSON.parse(JSON.stringify(s)); } return JSON.parse(r); };
    const setD = (k, v) => localStorage.setItem(k, JSON.stringify(v));
    const leerPass = c => { try { return atob(c.pass || ''); } catch { return ''; } };
    const escHtml = s => String(s || '').replace(/[&<>"']/g, m => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[m]));

    function poblarSelectsEspecialidad() {
      const opts = ESPECIALIDADES.map(e => `<option value="${e}">${e}</option>`).join('');
      document.querySelectorAll('.select-especialidad').forEach(s => { s.innerHTML = opts; });
      document.getElementById('filtroAreaAlumnos').innerHTML = `<option value="Todos">Todos</option>` + opts;
      document.getElementById('filtroNivelVista').innerHTML = `<option value="Todos">Todos los niveles</option>` + opts;
      actualizarSelectMaterias('gnNivel', 'gnMateria');
      actualizarSelectMaterias('mnNivel', 'mnMateria');
    }

    function actualizarSelectMaterias(idNivel, idMateria) {
      const nivel = document.getElementById(idNivel).value;
      const selMat = document.getElementById(idMateria);
      const mats = MATERIAS_POR_NIVEL[nivel] || [];
      if (mats.length) {
        selMat.disabled = false;
        selMat.innerHTML = mats.map(m => `<option value="${m}">${m}</option>`).join('');
      } else {
        selMat.innerHTML = `<option value="General">General (sin materias)</option>`;
        selMat.disabled = true;
      }
    }
    poblarSelectsEspecialidad();

    function abrirModal(rol) { document.getElementById('modalLogin').style.display = 'flex'; document.getElementById('loginError').innerText = ''; selRol(rol || 'Alumno'); }
    function cerrarModal() { document.getElementById('modalLogin').style.display = 'none'; }
    function selRol(rol) {
      rolLogin = rol; document.getElementById('loginRolTxt').innerText = rol;
      document.querySelectorAll('.rol-btn').forEach(b => b.classList.remove('activo'));
      document.getElementById('rolBtn' + rol)?.classList.add('activo');
    }

    function loginUsuario(e) {
      e.preventDefault();
      const u = document.getElementById('loginUser').value.trim().toLowerCase(), p = document.getElementById('loginPass').value;
      const c = getD(K_CUENTAS, seedCuentas).find(x => x.usuario.toLowerCase() === u && x.rol === rolLogin && x.pass === btoa(p));
      if (!c) { document.getElementById('loginError').innerText = 'Credenciales o rol incorrectos.'; return; }
      if (!c.activa) { document.getElementById('loginError').innerText = 'Cuenta suspendida.'; return; }
      sesion = c; cerrarModal(); renderPortal();
    }

    function cerrarSesion() {
      clearInterval(timerInterval); sesion = null;
      document.getElementById('plataformaPrivada').style.display = 'none';
      document.getElementById('navPrivadoBtns').style.display = 'none';
      document.getElementById('contenidoPublico').style.display = 'block';
      document.getElementById('navPublico').style.display = 'flex';
      document.getElementById('navPublicoBtns').style.display = 'flex';
    }
    function irInicio() { if (!sesion) window.scrollTo({ top: 0, behavior: 'smooth' }); }

    function renderPortal() {
      document.getElementById('contenidoPublico').style.display = 'none';
      document.getElementById('navPublico').style.display = 'none';
      document.getElementById('navPublicoBtns').style.display = 'none';
      document.getElementById('navPrivadoBtns').style.display = 'flex';
      document.getElementById('navUserLabel').innerText = `${sesion.usuario} (${sesion.rol})`;
      document.getElementById('plataformaPrivada').style.display = 'block';
      document.getElementById('portalTitulo').innerText = `Portal ${sesion.rol} — ${sesion.nombre}`;
      document.getElementById('portalSubtitulo').innerText = `Usuario: ${sesion.usuario}`;

      const tabs = document.getElementById('tabsPortal'); tabs.innerHTML = '';
      if (sesion.rol === 'Admin') {
        addTab(tabs, 'Cuentas y Alumnos', 'tabCuentas');
        addTab(tabs, 'Por Nivel (Grabaciones y Material)', 'tabPorNivel');
        addTab(tabs, 'Asistencia', 'tabAsistencia');
        addTab(tabs, 'Horarios Docentes', 'tabHorarios');
        addTab(tabs, 'Calendario Escolar', 'tabCalendario');
        addTab(tabs, 'Formularios y Exámenes', 'tabConstructor');
        activarTab('tabCuentas');
      } else if (sesion.rol === 'Docente') {
        addTab(tabs, 'Por Nivel (Grabaciones y Material)', 'tabPorNivel');
        addTab(tabs, 'Asistencia ("Ya estoy en clase")', 'tabAsistencia');
        addTab(tabs, 'Mi Horario', 'tabHorarios');
        addTab(tabs, 'Calendario Escolar', 'tabCalendario');
        addTab(tabs, 'Formularios y Exámenes', 'tabConstructor');
        activarTab('tabPorNivel');
      } else {
        addTab(tabs, 'Formularios y Calificaciones', 'tabAlumnoEval');
        addTab(tabs, 'Por Nivel (Grabaciones y Material)', 'tabPorNivel');
        addTab(tabs, 'Horarios', 'tabHorarios');
        addTab(tabs, 'Calendario Escolar', 'tabCalendario');
        activarTab('tabAlumnoEval');
      }
    }

    function addTab(el, label, target) {
      const b = document.createElement('button'); b.className = 'tab-btn'; b.innerText = label; b.dataset.target = target;
      b.onclick = () => activarTab(target); el.appendChild(b);
    }

    function activarTab(target) {
      document.querySelectorAll('.tab-btn').forEach(b => b.classList.toggle('activo', b.dataset.target === target));
      document.querySelectorAll('.tab-panel').forEach(p => p.style.display = p.id === target ? 'block' : 'none');
      if (target === 'tabCuentas') { renderCuentas(); renderAlumnosPorArea(); }
      if (target === 'tabPorNivel') { setupPorNivel(); renderPorNivel(); }
      if (target === 'tabAsistencia') { setupAsistencia(); renderHistorialAsistencia(); }
      if (target === 'tabHorarios') { setupHorarios(); renderHorarios(); }
      if (target === 'tabCalendario') { renderCalendarioVisual(); }
      if (target === 'tabConstructor') { initConstructor(); renderFormsAdmin(); renderEntregas(); }
      if (target === 'tabAlumnoEval') { renderFormsAlumno(); renderMisCalif(); }
    }

    /* CUENTAS */
    function crearCuentaRol(e, rol) {
      e.preventDefault();
      const lista = getD(K_CUENTAS, seedCuentas);
      const mapPrefix = { Admin: 'ad', Docente: 'd', Alumno: 'a' };
      const p = mapPrefix[rol];
      const nombre = document.getElementById(`${p}Nombre`).value.trim();
      const usuario = document.getElementById(`${p}User`).value.trim().toLowerCase().replace(/\s+/g, '');
      const pass = document.getElementById(`${p}Pass`).value;
      const msgEl = document.getElementById(rol === 'Admin' ? 'msgAdmin' : (rol === 'Docente' ? 'msgDocente' : 'msgAlumno'));
      if (lista.some(x => x.usuario.toLowerCase() === usuario)) { msgEl.innerText = 'Ese usuario ya existe.'; return; }
      lista.push({ id: Date.now(), nombre, rol, usuario, pass: btoa(pass), activa: true });
      setD(K_CUENTAS, lista); e.target.reset();
      msgEl.innerText = `${rol} creado: ${usuario}`;
      renderCuentas(); renderAlumnosPorArea();
    }

    function toggleCuenta(id) { setD(K_CUENTAS, getD(K_CUENTAS, seedCuentas).map(c => c.id === id ? { ...c, activa: !c.activa } : c)); renderCuentas(); renderAlumnosPorArea(); }
    function borrarCuenta(id) { if (sesion.id === id) return alert('No puedes eliminar tu propia sesión.'); setD(K_CUENTAS, getD(K_CUENTAS, seedCuentas).filter(c => c.id !== id)); renderCuentas(); renderAlumnosPorArea(); }

    function togglePassFila(id) {
      if (passVisibles.has(id)) passVisibles.delete(id); else passVisibles.add(id);
      renderCuentas(); renderAlumnosPorArea();
    }
    function toggleMostrarTodasPass(rol) {
      const next = !rolPassVisibleGlobal[rol];
      rolPassVisibleGlobal[rol] = next;
      getD(K_CUENTAS, seedCuentas).filter(c => c.rol === rol).forEach(c => {
        if (next) passVisibles.add(c.id); else passVisibles.delete(c.id);
      });
      renderCuentas(); renderAlumnosPorArea();
    }

    function celdaPass(c) {
      const visible = passVisibles.has(c.id) || rolPassVisibleGlobal[c.rol];
      const plain = leerPass(c);
      return `<span class="pass-code">${visible ? escHtml(plain) : '••••••••'}</span> <button type="button" class="btn-mini btn-gris" onclick="togglePassFila(${c.id})">${visible ? 'Ocultar' : 'Ver'}</button>`;
    }

    function abrirEditarAlumno(id) {
      const a = getD(K_CUENTAS, seedCuentas).find(x => x.id === id); if (!a) return;
      document.getElementById('editId').value = a.id; document.getElementById('editNombre').value = a.nombre;
      document.getElementById('editUsuario').value = a.usuario;
      document.getElementById('editActiva').value = String(a.activa); document.getElementById('editPass').value = '';
      document.getElementById('modalEditarAlumno').style.display = 'flex';
    }
    function cerrarModalAlumno() { document.getElementById('modalEditarAlumno').style.display = 'none'; }
    function guardarEdicionAlumno(e) {
      e.preventDefault();
      const id = Number(document.getElementById('editId').value), nuevaPass = document.getElementById('editPass').value;
      const lista = getD(K_CUENTAS, seedCuentas).map(c => c.id !== id ? c : {
        ...c, nombre: document.getElementById('editNombre').value.trim(),
        usuario: document.getElementById('editUsuario').value.trim().toLowerCase().replace(/\s+/g, ''),
        activa: document.getElementById('editActiva').value === 'true',
        pass: nuevaPass ? btoa(nuevaPass) : c.pass
      });
      setD(K_CUENTAS, lista); cerrarModalAlumno(); renderCuentas(); renderAlumnosPorArea();
    }

    function renderCuentas() {
      const cuentas = getD(K_CUENTAS, seedCuentas);
      const fila = c => `<tr>
        <td><strong>${escHtml(c.nombre)}</strong></td>
        <td>${escHtml(c.usuario)}</td>
        <td>${celdaPass(c)}</td>
        <td><span class="badge ${c.activa ? 'ok' : 'off'}">${c.activa ? 'Activo' : 'Suspendido'}</span></td>
        <td>
          <button class="btn-mini btn-gris" onclick="toggleCuenta(${c.id})">${c.activa ? 'Suspender' : 'Activar'}</button>
          ${c.rol === 'Alumno' ? `<button class="btn-mini btn-azul" onclick="abrirEditarAlumno(${c.id})">Editar</button>` : ''}
          <button class="btn-mini btn-rojo" onclick="borrarCuenta(${c.id})">Borrar</button>
        </td>
      </tr>`;
      document.getElementById('tbodyAdminsList').innerHTML = cuentas.filter(c => c.rol === 'Admin').map(fila).join('') || '<tr><td colspan="5">Sin administradores.</td></tr>';
      document.getElementById('tbodyDocentesList').innerHTML = cuentas.filter(c => c.rol === 'Docente').map(fila).join('') || '<tr><td colspan="5">Sin docentes.</td></tr>';
    }

    function renderAlumnosPorArea() {
      const alumnos = getD(K_CUENTAS, seedCuentas).filter(c => c.rol === 'Alumno');
      document.getElementById('tbodyAlumnosArea').innerHTML = alumnos.length ? alumnos.map(a => `<tr>
        <td>${escHtml(a.nombre)}</td>
        <td>${escHtml(a.usuario)}</td>
        <td>${celdaPass(a)}</td>
        <td><span class="badge ${a.activa ? 'ok' : 'off'}">${a.activa ? 'Activo' : 'Suspendido'}</span></td>
        <td>
          <button class="btn-mini btn-gris" onclick="toggleCuenta(${a.id})">${a.activa ? 'Suspender' : 'Activar'}</button>
          <button class="btn-mini btn-azul" onclick="abrirEditarAlumno(${a.id})">Editar alumno</button>
          <button class="btn-mini btn-rojo" onclick="borrarCuenta(${a.id})">Borrar</button>
        </td>
      </tr>`).join('') : '<tr><td colspan="5">Sin alumnos registrados.</td></tr>';
    }

    /* EXPORTAR PDF CON DISEÑO CREAR-E */
    function descargarListaPDF(rol) {
      const titulos = {
        Admin: 'Directorio de Administradores',
        Docente: 'Directorio de Docentes',
        Alumno: 'Directorio de Alumnos'
      };
      const cuentas = getD(K_CUENTAS, seedCuentas).filter(c => c.rol === rol);
      const fecha = new Date().toLocaleString('es-MX');
      const activos = cuentas.filter(c => c.activa).length;

      const filas = cuentas.length
        ? cuentas.map((c, i) => `
          <tr>
            <td class="num">${i + 1}</td>
            <td><strong>${escHtml(c.nombre)}</strong></td>
            <td class="mono">${escHtml(c.usuario)}</td>
            <td class="mono pass">${escHtml(leerPass(c))}</td>
            <td><span class="estado ${c.activa ? 'activo' : 'suspendido'}">${c.activa ? 'Activo' : 'Suspendido'}</span></td>
          </tr>`).join('')
        : `<tr><td colspan="5" style="text-align:center; padding:18px; color:#64748B;">No hay cuentas registradas en esta lista.</td></tr>`;

      const htmlPdf = `<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>${titulos[rol]} - CREAR-E</title>
  <style>
    @page { size: letter; margin: 16mm; }
    * { box-sizing: border-box; font-family: 'Segoe UI', system-ui, sans-serif; }
    body { margin: 0; color: #162B4E; background: #FFFFFF; }
    .banner {
      background: linear-gradient(120deg, #162B4E 0%, #2C4A7A 100%);
      color: #FFFFFF; padding: 20px 24px; border-radius: 10px;
      border-bottom: 5px solid #EE6C4D; display: flex; justify-content: space-between; align-items: center;
    }
    .brand { font-size: 24px; font-weight: 900; letter-spacing: 0.5px; }
    .subbrand { font-size: 12px; opacity: 0.9; margin-top: 2px; }
    .meta-der { text-align: right; font-size: 11px; line-height: 1.5; }
    .resumen { display: flex; gap: 12px; margin: 16px 0; }
    .kpi { flex: 1; background: #F8FAFC; border: 1px solid #CBD5E1; border-left: 4px solid #EE6C4D; border-radius: 8px; padding: 10px 14px; }
    .kpi-lbl { font-size: 10px; text-transform: uppercase; color: #475569; font-weight: 700; }
    .kpi-val { font-size: 18px; font-weight: 800; color: #162B4E; margin-top: 2px; }
    table { width: 100%; border-collapse: collapse; font-size: 12px; margin-top: 8px; }
    th { background: #162B4E; color: #FFFFFF; text-align: left; padding: 10px; font-size: 11px; letter-spacing: 0.3px; }
    td { padding: 9px 10px; border-bottom: 1px solid #E2E8F0; }
    tbody tr:nth-child(even) { background: #F8FAFC; }
    .num { width: 42px; color: #64748B; font-weight: 700; }
    .mono { font-family: ui-monospace, Consolas, monospace; font-size: 11px; }
    .pass { background: #FFF7ED; color: #9A3412; border-radius: 4px; font-weight: 700; }
    .estado { display: inline-block; padding: 2px 8px; border-radius: 999px; font-size: 10px; font-weight: 700; }
    .activo { background: #DCFCE7; color: #166534; }
    .suspendido { background: #FEE2E2; color: #991B1B; }
    .pie { margin-top: 18px; padding-top: 10px; border-top: 1px solid #CBD5E1; font-size: 10px; color: #64748B; display: flex; justify-content: space-between; }
    .no-print { margin-bottom: 12px; text-align: right; }
    .btn-imp { background: #EE6C4D; color: #fff; border: none; padding: 8px 14px; border-radius: 6px; font-weight: 700; cursor: pointer; }
    @media print { .no-print { display: none; } }
  </style>
</head>
<body>
  <div class="no-print"><button class="btn-imp" onclick="window.print()">Guardar / Imprimir PDF</button></div>
  <div class="banner">
    <div>
      <div class="brand">CREAR-E</div>
      <div class="subbrand">Centro de Regularización · ${titulos[rol]}</div>
    </div>
    <div class="meta-der">
      <div><strong>Emisión:</strong> ${escHtml(fecha)}</div>
      <div><strong>Generado por:</strong> ${escHtml(sesion ? sesion.usuario : 'Administración')}</div>
      </div>
  </div>
  <div class="resumen">
    <div class="kpi"><div class="kpi-lbl">Total de cuentas</div><div class="kpi-val">${cuentas.length}</div></div>
    <div class="kpi"><div class="kpi-lbl">Activas</div><div class="kpi-val">${activos}</div></div>
    <div class="kpi"><div class="kpi-lbl">Suspendidas</div><div class="kpi-val">${cuentas.length - activos}</div></div>
  </div>
  <table>
    <thead>
      <tr><th>#</th><th>Nombre completo</th><th>Usuario</th><th>Contraseña</th><th>Estado</th></tr>
    </thead>
    <tbody>${filas}</tbody>
  </table>
  <div class="pie">
    <span>Documento de uso administrativo interno — Confidencial</span>
    <span>WhatsApp: 221 281 8357</span>
  </div>
  <script>window.onload = () => setTimeout(() => window.print(), 200);<\/script>
</body>
</html>`;

      const win = window.open('', '_blank');
      if (!win) { alert('Permite las ventanas emergentes para descargar el PDF.'); return; }
      win.document.open();
      win.document.write(htmlPdf);
      win.document.close();
    }

    /* POR NIVEL Y MATERIAS */
    function setupPorNivel() {
      const puede = sesion.rol === 'Docente' || sesion.rol === 'Admin';
      document.getElementById('cardCargaNivel').style.display = puede ? 'block' : 'none';
      ['gnNivel', 'mnNivel'].forEach((id, idx) => {
        actualizarSelectMaterias(id, idx === 0 ? 'gnMateria' : 'mnMateria');
      });
      document.getElementById('filtroNivelVista').disabled = false;
    }

    function subirGrabacionNivel(e) {
      e.preventDefault();
      const ruta = document.getElementById('gnNivel').value;
      const materia = MATERIAS_POR_NIVEL[ruta] ? document.getElementById('gnMateria').value : 'General';
      const lista = getD(K_GRAB, seedGrab);
      lista.unshift({ id: Date.now(), titulo: document.getElementById('gnTitulo').value.trim(), fecha: document.getElementById('gnFecha').value, ruta, materia, url: document.getElementById('gnUrl').value.trim(), notas: document.getElementById('gnNotas').value.trim(), autor: sesion.usuario });
      setD(K_GRAB, lista); e.target.reset(); setupPorNivel(); renderPorNivel();
    }

    function subirMaterialNivel(e) {
      e.preventDefault();
      const file = document.getElementById('mnArchivo').files[0]; if (!file) return;
      if (file.size > 2 * 1024 * 1024) { document.getElementById('msgMatNivel').innerText = 'El archivo supera los 2 MB.'; return; }
      const ruta = document.getElementById('mnNivel').value;
      const materia = MATERIAS_POR_NIVEL[ruta] ? document.getElementById('mnMateria').value : 'General';
      const reader = new FileReader();
      reader.onload = () => {
        const lista = getD(K_MAT, []);
        lista.unshift({ id: Date.now(), titulo: document.getElementById('mnTitulo').value.trim(), ruta, materia, desc: document.getElementById('mnDesc').value.trim(), nombreArchivo: file.name, mime: file.type, dataUrl: reader.result, autor: sesion.usuario });
        setD(K_MAT, lista); e.target.reset(); setupPorNivel();
        document.getElementById('msgMatNivel').innerText = `Material subido en ${materia}: ${file.name}`;
        renderPorNivel();
      };
      reader.readAsDataURL(file);
    }

    function prepararSubidaEnMateria(nivel, materia) {
      document.getElementById('gnNivel').value = nivel;
      document.getElementById('mnNivel').value = nivel;
      actualizarSelectMaterias('gnNivel', 'gnMateria');
      actualizarSelectMaterias('mnNivel', 'mnMateria');
      document.getElementById('gnMateria').value = materia;
      document.getElementById('mnMateria').value = materia;
      document.getElementById('cardCargaNivel').scrollIntoView({ behavior: 'smooth' });
    }

    function renderBloqueRecursos(gList, mList) {
      return `
        <div class="sub-bloque">
          <h6>🎥 Clases Grabadas (${gList.length})</h6>
          ${gList.length ? gList.map(g => `<div style="margin-bottom:0.4rem; font-size:0.82rem;">
            <strong>${escHtml(g.titulo)}</strong> <small>(${escHtml(g.fecha)})</small>
            ${g.notas ? `<div><small>${escHtml(g.notas)}</small></div>` : ''}
            <a href="${escHtml(g.url)}" target="_blank" class="btn-mini btn-azul" style="text-decoration:none;">Ver grabación</a>
          </div>`).join('') : '<small style="color:var(--texto-suave);">Sin grabaciones.</small>'}
        </div>
        <div class="sub-bloque">
          <h6>📄 Material Didáctico (${mList.length})</h6>
          ${mList.length ? mList.map(m => `<div style="margin-bottom:0.4rem; font-size:0.82rem;">
            <strong>${escHtml(m.titulo)}</strong> <small>(${escHtml(m.nombreArchivo)})</small>
            ${m.desc ? `<div><small>${escHtml(m.desc)}</small></div>` : ''}
            ${m.mime && m.mime.startsWith('image/') ? `<img src="${m.dataUrl}" alt="${escHtml(m.titulo)}" style="max-width:100%; max-height:105px; border-radius:6px; margin-top:0.25rem; display:block;">` : ''}
            <a href="${m.dataUrl}" download="${escHtml(m.nombreArchivo)}" class="btn-mini btn-gris" style="text-decoration:none;">Descargar</a>
          </div>`).join('') : '<small style="color:var(--texto-suave);">Sin material didáctico.</small>'}
        </div>`;
    }

    function renderPorNivel() {
      const filtro = document.getElementById('filtroNivelVista').value;
      const niveles = filtro === 'Todos' ? ESPECIALIDADES : [filtro];
      const grab = getD(K_GRAB, seedGrab);
      const mat = getD(K_MAT, []);
      const puedeSubir = sesion.rol === 'Docente' || sesion.rol === 'Admin';

      document.getElementById('gridNiveles').innerHTML = niveles.map(niv => {
        const materias = MATERIAS_POR_NIVEL[niv];
        if (materias) {
          const cardsMat = materias.map(matNombre => {
            const gList = grab.filter(x => x.ruta === niv && x.materia === matNombre);
            const mList = mat.filter(x => x.ruta === niv && x.materia === matNombre);
            const btnSubir = puedeSubir
              ? `<button type="button" class="btn-mini btn-azul" onclick="prepararSubidaEnMateria('${niv}','${matNombre}')">+ Subir</button>`
              : '';
            return `<div class="materia-card">
              <h5><span>${matNombre}</span>${btnSubir}</h5>
              ${renderBloqueRecursos(gList, mList)}
            </div>`;
          }).join('');
          return `<div class="nivel-card"><h4>${niv}</h4><div class="grid-3">${cardsMat}</div></div>`;
        }

        const gList = grab.filter(x => x.ruta === niv);
        const mList = mat.filter(x => x.ruta === niv);
        return `<div class="nivel-card"><h4>${niv}</h4>${renderBloqueRecursos(gList, mList)}</div>`;
      }).join('');
    }

    /* ASISTENCIA */
    function setupAsistencia() {
      document.getElementById('asFecha').valueAsDate = new Date();
      const sel = document.getElementById('asGrupo');
      let grupos = getD(K_HORARIOS, seedHorarios);
      if (sesion.rol === 'Docente') grupos = grupos.filter(h => h.docenteUsuario === sesion.usuario);
      sel.innerHTML = grupos.length ? grupos.map(g => `<option value="${g.grupo}">${g.grupo}</option>`).join('') : ESPECIALIDADES.map(e => `<option value="${e}">${e}</option>`).join('');
      cargarAlumnosAsistencia();
    }
    function cargarAlumnosAsistencia() {
      const alumnos = getD(K_CUENTAS, seedCuentas).filter(c => c.rol === 'Alumno' && c.activa);
      document.getElementById('tbodyPasarLista').innerHTML = alumnos.length ? alumnos.map(a => `<tr>
        <td><strong>${escHtml(a.nombre)}</strong><br><small>${escHtml(a.usuario)}</small></td>
        <td><select class="as-estado-select" data-user="${escHtml(a.usuario)}"><option value="Asistencia">Presente</option><option value="Falta">Falta</option><option value="Retardo">Retardo</option><option value="Justificado">Justificado</option></select></td>
      </tr>`).join('') : '<tr><td colspan="2">Sin alumnos activos.</td></tr>';
    }
    function guardarAsistencia() {
      const fecha = document.getElementById('asFecha').value, grupo = document.getElementById('asGrupo').value;
      if (!fecha || !grupo) return;
      let reg = getD(K_ASISTENCIA, seedAsistencia);
      document.querySelectorAll('.as-estado-select').forEach(sel => {
        const u = sel.dataset.user;
        reg = reg.filter(r => !(r.fecha === fecha && r.grupo === grupo && r.alumno === u));
        reg.push({ fecha, grupo, alumno: u, estado: sel.value, docente: sesion.usuario });
      });
      setD(K_ASISTENCIA, reg);
      document.getElementById('msgAsistencia').innerText = `✓ Asistencia registrada para ${grupo} (${fecha}).`;
      renderHistorialAsistencia();
    }
    function renderHistorialAsistencia() {
      let lista = getD(K_ASISTENCIA, seedAsistencia);
      if (sesion.rol === 'Docente') lista = lista.filter(r => r.docente === sesion.usuario);
      document.getElementById('tbodyHistorialAsistencia').innerHTML = lista.length ? lista.map(r => `<tr><td>${escHtml(r.fecha)}</td><td>${escHtml(r.grupo)}</td><td>${escHtml(r.alumno)}</td><td><span class="badge ${r.estado==='Asistencia'?'ok':(r.estado==='Falta'?'off':'warn')}">${escHtml(r.estado)}</span></td></tr>`).join('') : '<tr><td colspan="4">Sin registros.</td></tr>';
    }

    /* HORARIOS */
    function setupHorarios() {
      const esAdmin = sesion.rol === 'Admin';
      document.getElementById('cardAsignarHorario').style.display = esAdmin ? 'block' : 'none';
      document.getElementById('tituloHorarios').innerText = 'Horarios de cursos';
      if (esAdmin) {
        const docs = getD(K_CUENTAS, seedCuentas).filter(c => c.rol === 'Docente');
        document.getElementById('hDocente').innerHTML = docs.map(d => `<option value="${escHtml(d.usuario)}">${escHtml(d.nombre)}</option>`).join('');
      }
    }
    function guardarHorario(e) {
      e.preventDefault();
      const docUser = document.getElementById('hDocente').value, doc = getD(K_CUENTAS, seedCuentas).find(c => c.usuario === docUser);
      const lista = getD(K_HORARIOS, seedHorarios).filter(h => h.docenteUsuario !== docUser);
      const grupoTxt = document.getElementById('hGrupo').value.trim();
      lista.push({ docenteUsuario: docUser, docenteNombre: doc ? doc.nombre : docUser, ruta: grupoTxt || 'General', dias: document.getElementById('hDias').value.trim(), hora: document.getElementById('hHora').value.trim(), grupo: grupoTxt });
      setD(K_HORARIOS, lista); e.target.reset(); renderHorarios();
    }
    function renderHorarios() {
      let lista = getD(K_HORARIOS, seedHorarios);
      if (sesion.rol === 'Docente') lista = lista.filter(h => h.docenteUsuario === sesion.usuario);
      document.getElementById('tbodyHorarios').innerHTML = lista.length ? lista.map(h => `<tr><td>${escHtml(h.docenteNombre)}</td><td>${escHtml(h.ruta)}</td><td>${escHtml(h.dias)}</td><td><strong>${escHtml(h.hora)}</strong></td><td>${escHtml(h.grupo || '-')}</td></tr>`).join('') : '<tr><td colspan="5">Sin horarios asignados.</td></tr>';
    }

    /* CALENDARIO */
    function renderCalendarioVisual() {
      const esAdmin = sesion.rol === 'Admin', publicado = localStorage.getItem(K_CAL_PUB) !== 'false';
      document.getElementById('controlesCalAdmin').style.display = esAdmin ? 'flex' : 'none';
      const badge = document.getElementById('estadoCalBadge'); badge.className = `badge ${publicado ? 'ok' : 'warn'}`; badge.innerText = publicado ? 'Publicado' : 'Borrador';
      const grid = document.getElementById('gridCalendarioAnual');
      if (!esAdmin && !publicado) { grid.innerHTML = '<p style="color:var(--texto-suave);">El calendario escolar aún está en edición.</p>'; return; }
      const mapa = getD(K_CAL_MAP, seedCalendarioMapa);
      grid.innerHTML = mesesCiclo.map(m => {
        const primerDia = new Date(m.y, m.m, 1).getDay(), totalDias = new Date(m.y, m.m + 1, 0).getDate();
        let celdas = '';
        for (let i = 0; i < primerDia; i++) celdas += '<div></div>';
        for (let d = 1; d <= totalDias; d++) {
          const key = `${m.y}-${String(m.m + 1).padStart(2, '0')}-${String(d).padStart(2, '0')}`;
          const tipo = mapa[key] || 'normal', cls = tipo !== 'normal' ? `cal-${tipo}` : '';
          celdas += `<div class="dia-celda ${cls} ${esAdmin ? 'editable' : ''}" ${esAdmin ? `onclick="pintarDiaCal('${key}')"` : ''} title="${key} · ${tipo}">${d}</div>`;
        }
        return `<div class="mes-card"><div class="mes-header"><span>${m.nombre}</span></div><div class="mes-dias-sem"><span>D</span><span>L</span><span>M</span><span>M</span><span>J</span><span>V</span><span>S</span></div><div class="mes-grid">${celdas}</div></div>`;
      }).join('');
    }
    function pintarDiaCal(key) {
      if (sesion.rol !== 'Admin') return;
      const tipo = document.getElementById('pincelTipo').value, mapa = getD(K_CAL_MAP, seedCalendarioMapa);
      if (tipo === 'normal') delete mapa[key]; else mapa[key] = tipo;
      setD(K_CAL_MAP, mapa); renderCalendarioVisual();
    }
    function publicarCalendario() { if (sesion.rol !== 'Admin') return; localStorage.setItem(K_CAL_PUB, 'true'); renderCalendarioVisual(); alert('Calendario publicado.'); }

    /* FORMULARIOS Y EXÁMENES */
    function initConstructor() {
      const sel = document.getElementById('fRuta');
      sel.disabled = false;
      actualizarReglasTipo();
      if (!draftPreguntas.length) draftPreguntas = [{ texto: '', tipo: 'corta', opciones: ['A', 'B', 'C'], correcta: '', puntos: 5 }];
      renderDraftPreguntas();
    }
    function actualizarReglasTipo() {
      const ruta = document.getElementById('fRuta').value, tipo = document.getElementById('fTipo');
      const permitido = ruta.startsWith('Regularización');
      tipo.querySelector('option[value="Examen"]').disabled = !permitido;
      if (!permitido && tipo.value === 'Examen') tipo.value = 'Diagnóstico';
    }
    function agregarPreguntaDraft() { draftPreguntas.push({ texto: '', tipo: 'corta', opciones: ['A', 'B', 'C'], correcta: '', puntos: 5 }); renderDraftPreguntas(); }
    function renderDraftPreguntas() {
      document.getElementById('listaPreguntasDraft').innerHTML = draftPreguntas.map((p, i) => `<div class="pregunta-box">
        <div class="campo"><label>Pregunta ${i + 1}</label><input type="text" value="${escHtml(p.texto)}" oninput="draftPreguntas[${i}].texto=this.value"></div>
        <div class="fila-2">
          <div class="campo"><label>Formato</label><select onchange="draftPreguntas[${i}].tipo=this.value; renderDraftPreguntas();"><option value="corta" ${p.tipo==='corta'?'selected':''}>Respuesta corta</option><option value="opcion" ${p.tipo==='opcion'?'selected':''}>Opción múltiple</option></select></div>
          <div class="campo"><label>Puntos</label><input type="number" min="1" value="${p.puntos}" oninput="draftPreguntas[${i}].puntos=Number(this.value)||1"></div>
        </div>
        ${p.tipo === 'opcion' ? `<div class="campo"><label>Opciones (coma)</label><input type="text" value="${escHtml(p.opciones.join(', '))}" oninput="draftPreguntas[${i}].opciones=this.value.split(',').map(s=>s.trim()).filter(Boolean)"></div>` : ''}
        <div class="campo"><label>Respuesta correcta</label><input type="text" value="${escHtml(p.correcta)}" oninput="draftPreguntas[${i}].correcta=this.value"></div>
        ${draftPreguntas.length > 1 ? `<button type="button" class="btn-mini btn-rojo" onclick="draftPreguntas.splice(${i},1); renderDraftPreguntas();">Quitar</button>` : ''}
      </div>`).join('');
    }
    function guardarFormulario(e) {
      e.preventDefault();
      const ruta = document.getElementById('fRuta').value, tipo = document.getElementById('fTipo').value, msg = document.getElementById('msgForm');
      if (tipo === 'Examen' && !ruta.startsWith('Regularización')) { msg.innerText = 'Exámenes solo en áreas de Regularización.'; return; }
      if (draftPreguntas.some(p => !p.texto.trim() || !p.correcta.trim())) { msg.innerText = 'Completa preguntas y respuestas correctas.'; return; }
      msg.innerText = '';
      const forms = getD(K_FORMS, seedForms);
      forms.push({ id: Date.now(), titulo: document.getElementById('fTitulo').value.trim(), tipo, ruta, tiempoMin: Math.max(0, Number(document.getElementById('fTiempo').value) || 0), estado: document.getElementById('fEstado').value, creador: sesion.usuario, preguntas: JSON.parse(JSON.stringify(draftPreguntas)) });
      setD(K_FORMS, forms); e.target.reset(); draftPreguntas = []; initConstructor(); renderFormsAdmin();
    }
    const puedeGestionar = f => sesion.rol === 'Admin' || sesion.rol === 'Docente';
    function estadoForm(id, estado) { setD(K_FORMS, getD(K_FORMS, seedForms).map(f => (f.id === id && puedeGestionar(f)) ? { ...f, estado } : f)); renderFormsAdmin(); }
    function tiempoForm(id) { const v = prompt('Minutos límite (0 = sin límite):'); if (v === null) return; setD(K_FORMS, getD(K_FORMS, seedForms).map(f => (f.id === id && puedeGestionar(f)) ? { ...f, tiempoMin: Math.max(0, Number(v) || 0) } : f)); renderFormsAdmin(); }
    function borrarForm(id) { setD(K_FORMS, getD(K_FORMS, seedForms).filter(f => !(f.id === id && puedeGestionar(f)))); renderFormsAdmin(); }
    function renderFormsAdmin() {
      document.getElementById('tbodyForms').innerHTML = getD(K_FORMS, seedForms).map(f => `<tr>
        <td><strong>${escHtml(f.titulo)}</strong><br><small>Por: ${escHtml(f.creador)}</small></td><td>${escHtml(f.ruta)} · ${escHtml(f.tipo)}</td><td>${f.tiempoMin ? f.tiempoMin + ' min' : 'Sin límite'}</td>
        <td><span class="badge ${f.estado==='Publicado'?'ok':(f.estado==='Borrador'?'warn':'off')}">${escHtml(f.estado)}</span></td>
        <td>${puedeGestionar(f) ? `<button class="btn-mini btn-gris" onclick="estadoForm(${f.id},'Publicado')">Publicar</button><button class="btn-mini btn-gris" onclick="estadoForm(${f.id},'Cerrado')">Cerrar</button><button class="btn-mini btn-azul" onclick="tiempoForm(${f.id})">Tiempo</button><button class="btn-mini btn-rojo" onclick="borrarForm(${f.id})">Borrar</button>` : '<small>Solo lectura</small>'}</td>
      </tr>`).join('');
    }
    function renderEntregas() {
      document.getElementById('tbodyEntregas').innerHTML = getD(K_ENTREGAS, []).map(en => `<tr><td>${escHtml(en.alumno)}</td><td>${escHtml(en.titulo)}</td><td>${escHtml(en.ruta)}</td><td><strong>${escHtml(en.calificacion)}</strong></td><td>${escHtml(en.tiempoUsado)}</td><td>${escHtml(en.fecha)}</td></tr>`).join('');
    }

    function renderFormsAlumno() {
      const disp = getD(K_FORMS, seedForms).filter(f => f.estado === 'Publicado');
      document.getElementById('listaFormsAlumno').innerHTML = disp.length ? disp.map(f => `<div class="pregunta-box" style="display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:0.5rem;"><div><strong>${escHtml(f.titulo)}</strong> <span class="badge ok">${escHtml(f.tipo)}</span><br><small>${escHtml(f.ruta)} · Tiempo: ${f.tiempoMin ? f.tiempoMin + ' min' : 'Sin límite'}</small></div><button class="btn-primario" onclick="iniciarResolucion(${f.id})">Iniciar</button></div>`).join('') : '<p style="color:var(--texto-suave);">No hay formularios publicados.</p>';
    }
    function iniciarResolucion(id) {
      const form = getD(K_FORMS, seedForms).find(f => f.id === id); if (!form) return;
      clearInterval(timerInterval); formActivoId = form.id; segundosTranscurridos = 0;
      document.getElementById('areaResolucion').style.display = 'block';
      document.getElementById('resTitulo').innerText = `${form.titulo} (${form.tipo})`;
      document.getElementById('resultadoEntrega').innerHTML = '';
      document.getElementById('formResolver').innerHTML = form.preguntas.map((p, i) => {
        const inp = p.tipo === 'opcion' ? p.opciones.map(op => `<label style="display:block; margin:0.2rem 0;"><input type="radio" name="p_${i}" value="${escHtml(op)}" style="width:auto; margin-right:0.4rem;">${escHtml(op)}</label>`).join('') : `<input type="text" name="p_${i}" placeholder="Tu respuesta">`;
        return `<div class="pregunta-box"><strong>${i + 1}. ${escHtml(p.texto)}</strong> <small>(${p.puntos} pts)</small><div style="margin-top:0.45rem;">${inp}</div></div>`;
      }).join('') + `<button type="submit" class="btn-primario">Enviar y calificar</button>`;
      const reloj = document.getElementById('relojForm');
      if (form.tiempoMin > 0) {
        segundosRestantes = form.tiempoMin * 60; pintarReloj(reloj);
        timerInterval = setInterval(() => { segundosTranscurridos++; segundosRestantes--; pintarReloj(reloj); if (segundosRestantes <= 0) { clearInterval(timerInterval); enviarResolucion(null, true); } }, 1000);
      } else { reloj.innerText = 'Sin límite'; timerInterval = setInterval(() => { segundosTranscurridos++; }, 1000); }
    }
    function pintarReloj(el) { el.innerText = `Restante: ${String(Math.floor(segundosRestantes / 60)).padStart(2, '0')}:${String(segundosRestantes % 60).padStart(2, '0')}`; }
    function enviarResolucion(e, auto = false) {
      if (e) e.preventDefault(); clearInterval(timerInterval);
      const form = getD(K_FORMS, seedForms).find(f => f.id === formActivoId); if (!form) return;
      let pts = 0, total = 0, det = '';
      form.preguntas.forEach((p, i) => {
        total += p.puntos;
        const resp = p.tipo === 'opcion' ? (document.querySelector(`input[name="p_${i}"]:checked`)?.value || '') : (document.querySelector(`input[name="p_${i}"]`)?.value || '');
        const ok = resp.trim().toLowerCase() === p.correcta.trim().toLowerCase();
        if (ok) pts += p.puntos;
        det += `<li>${escHtml(p.texto)} — Tu respuesta: <strong>${escHtml(resp || 'Sin responder')}</strong> · Clave: <strong>${escHtml(p.correcta)}</strong> (${ok ? '✔' : '✘'})</li>`;
      });
      const pct = total ? Math.round((pts / total) * 100) : 0, calif = `${pts}/${total} (${pct}%)`, tiempoTxt = `${Math.floor(segundosTranscurridos / 60)}m ${segundosTranscurridos % 60}s`;
      const entregas = getD(K_ENTREGAS, []);
      entregas.unshift({ alumno: sesion.usuario, titulo: form.titulo, tipo: form.tipo, ruta: form.ruta, calificacion: calif, tiempoUsado: tiempoTxt, fecha: new Date().toLocaleDateString('es-MX') });
      setD(K_ENTREGAS, entregas);
      document.getElementById('formResolver').innerHTML = '';
      document.getElementById('resultadoEntrega').innerHTML = `<div class="resultado-box"><h4>${auto ? 'Tiempo agotado — Envío automático' : 'Calificación registrada'}</h4><p style="font-size:1.08rem; margin:0.35rem 0;"><strong>${calif}</strong> · Tiempo: ${tiempoTxt}</p><ul style="padding-left:1.2rem; font-size:0.86rem;">${det}</ul></div>`;
      renderMisCalif();
    }
    function renderMisCalif() {
      const mias = getD(K_ENTREGAS, []).filter(en => en.alumno === sesion.usuario);
      document.getElementById('tbodyMisCalif').innerHTML = mias.length ? mias.map(en => `<tr><td>${escHtml(en.titulo)}</td><td>${escHtml(en.tipo || '-')}</td><td><strong>${escHtml(en.calificacion)}</strong></td><td>${escHtml(en.tiempoUsado)}</td><td>${escHtml(en.fecha)}</td></tr>`).join('') : '<tr><td colspan="5">Aún no tienes calificaciones registradas.</td></tr>';
    }
  </script>
</body>
</html>
