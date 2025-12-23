# Documento de Diseño de Producto: Sistema Monedas Verdes (MV)

## 1. Visión del Producto
**"Participas como quieras, ganas según tu impacto."**
Monedas Verdes (MV) valida y recompensa el impacto ecológico real, facilitando una economía circular donde la confianza y la reputación son la moneda de cambio. No es solo un programa de puntos, es un protocolo de validación social y ecológica.

---

## 2. Perfil de Usuario y Flujo (UX Flow)
El usuario es el centro del ecosistema. Su perfil público es su "Hoja de Vida Ecológica".

### Flujo Principal:
1.  **Onboarding**: Registro simple -> Elección de Rol (Usuario / Empresa).
2.  **Validación (El Core)**:
    *   Usuario visita empresa aliada.
    *   Toma foto/video (Prueba de Vida).
    *   *Sistema*: Verifica geolocalización + Metadatos + Visión Artificial (Simulado).
3.  **Habilitación**: La empresa queda "Habilitada" en el perfil del usuario.
4.  **Recompensa**:
    *   **Inmediata**: Gana EXP (Reputación).
    *   **Diferida**: Gana MV (Valor canjeable) tras validación social/admin.
5.  **Socialización**: Comparte la reseña en el feed "Hace Raíces".

---

## 3. Sistema de Participación por Capas (No Forzado)

### Nivel 1: Usuario Semilla (Pasivo)
*   **Acción**: Sube foto/video ocasional y consume contenido.
*   **Beneficio**: Descuentos básicos (5-10%).
*   **Ganancia**: Baja generación de MV. EXP lenta.
*   **Perfil**: Básico (Nombre + Foto).

### Nivel 2: Usuario Brote (Activo - El Estándar)
*   **Acción**: Valida empresas recurrentemente. Escribe reseñas detalladas.
*   **Opción**: Puede activar "Misiones" (Retos gamificados) para bonus.
*   **Beneficio**: Descuentos preferenciales (10-20%). Acceso a eventos.
*   **Ganancia**: Multiplicador de MV x1.2.
*   **Perfil**: Insignias desbloqueadas + Galería de Impacto.

### Nivel 3: Usuario Bosque (Embajador)
*   **Acción**: "Hace Raíces". Conecta a otros usuarios. Trae nuevas empresas.
*   **Beneficio**: Reparto de ingresos (Revenue Share) o MV Premium.
*   **Ganancia**: Multiplicador de MV x1.5+. Monetización real posible.
*   **Perfil**: Verificado. Estadísticas públicas de impacto de su red.

---

## 4. Protocolo de Validación (Antifraude)

### Regla de Unicidad
*   Un usuario puede subir infinitas fotos, pero **solo la primera validación aprobada por empresa** cuenta para el "Mapa de Impacto" principal rewards grandes.
*   Las siguientes validaciones en la misma empresa suman EXP (fidelidad) pero pocas MV (para evitar granjas de farmear).

### Capas de Seguridad
1.  **Metadatos**: La foto debe tener fecha actual y GPS coincidente con la empresa.
2.  **Visión Computacional**: Detectar si es una foto real del lugar/producto (no pantalla negra, no foto de internet).
3.  **Validación Social**: La comunidad vota "Real" o "Fake" en el feed. Si un contenido recibe muchos reportes, se congela el saldo.

---

## 5. Economía de Recompensas (Lógica)

La fórmula de ganancia se basa en el **Valor Aportado**:

> **Recompensa Total = (Base MV + Bonus Calidad) × Multiplicador Nivel**

*   **Base MV**: 7 MV por validación nueva de empresa.
*   **Bonus Calidad**:
    *   +2 MV si incluye Video.
    *   +1 MV si la reseña tiene > 50 caracteres.
    *   +0.1 MV por cada Like único (Validación Social).
*   **Multiplicador Nivel**:
    *   Nivel 1: x1.0
    *   Nivel 2: x1.25
    *   Nivel 3: x1.5

---

## 6. Principios de Interfaz (UI Principles)

1.  **Ecología Premium**: No usar texturas de "cartón reciclado" sucias. Usar verdes vibrantes, blancos limpios, vidrio (glassmorphism) y tipografía moderna impecable.
2.  **Transparencia**: Mostrar siempre *por qué* se gana o pierde valor.
3.  **Feedback Instantáneo**: Cada acción (like, subida) debe tener una micro-animación satisfactoria.
4.  **Conexión Humana**: El feed social debe priorizar caras y productos reales, no logotipos corporativos.

## 7. Estructura del Perfil Público (Implementación)
*   **Hero**: Tarjeta de presentación con métricas clave (MV, EXP).
*   **Tabs**:
    *   *Galería*: Grid de empresas validadas (Prueba de variedad).
    *   *Raíces*: Grafo o lista de amigos e impacto conjunto.
    *   *Reseñas*: Feed de texto.
