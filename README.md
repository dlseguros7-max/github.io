<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Calculadora Rápida</title>
    <style>
        :root {
            --bg-primary: #e0e0e0;
            --bg-secondary: #d0d0d0;
            --card-bg: #ffffff;
            --text-primary: #333333;
            --text-secondary: #666666;
            --accent-blue: #4a90e2;
            --accent-green: #5cb85c;
            --accent-red: #e74c3c;
            --border-radius: 12px;
            --shadow: 0 4px 16px rgba(0, 0, 0, 0.1);
            --focus-ring: 0 0 0 3px rgba(74, 144, 226, 0.4);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: var(--bg-primary);
            color: var(--text-primary);
            max-width: 720px;
            margin: 30px auto;
            padding: 30px;
            line-height: 1.6;
            position: relative;
        }

        h1 {
            text-align: center;
            color: var(--accent-blue);
            margin-bottom: 40px;
            font-weight: 700;
            letter-spacing: -0.3px;
            font-size: clamp(24px, 3.5vw + 12px, 36px);
            font-family: 'Segoe UI Black', sans-serif;
            padding: 0 10px;
        }

        .section {
            background-color: var(--card-bg);
            padding: 28px;
            margin-bottom: 32px;
            border-radius: var(--border-radius);
            box-shadow: var(--shadow);
            border: 1px solid rgba(0, 0, 0, 0.05);
            transition: all 0.3s ease;
        }

        .section:focus-within {
            outline: 2px solid var(--accent-blue);
            transform: translateY(-2px);
            box-shadow: 0 8px 25px rgba(74, 144, 226, 0.2);
        }

        label {
            display: block;
            margin-top: 16px;
            font-weight: 600;
            color: var(--text-primary);
            font-size: 16px;
        }

        input, button {
            width: 100%;
            padding: 16px;
            margin-top: 8px;
            border: 1px solid #ddd;
            border-radius: var(--border-radius);
            font-size: 17px;
            background-color: var(--bg-secondary);
            color: var(--text-primary);
            transition: all 0.2s ease;
        }

        input:focus,
        button:focus {
            outline: none;
            box-shadow: var(--focus-ring);
        }

        input::placeholder {
            color: var(--text-secondary);
        }

        button {
            background-color: var(--accent-blue);
            color: white;
            cursor: pointer;
            margin-top: 20px;
            font-weight: bold;
            font-size: 17px;
            transition: background-color 0.2s, transform 0.1s;
        }

        button:hover {
            background-color: #3a7bd5;
            transform: translateY(-1px);
        }

        button:active {
            transform: translateY(0);
        }

        .copy-btn {
            background-color: var(--accent-green);
            color: white;
            border: none;
            border-radius: 6px;
            padding: 6px 14px;
            font-size: 15px;
            margin-left: 10px;
            cursor: pointer;
            font-weight: normal;
            transition: background-color 0.2s;
        }

        .copy-btn:hover {
            background-color: #48a448;
        }

        .result {
            margin-top: 20px;
            padding: 18px;
            background-color: #f0f7ff;
            border-radius: var(--border-radius);
            font-weight: 500;
            color: var(--text-primary);
            line-height: 1.7;
            border-left: 4px solid var(--accent-blue);
            word-break: break-word;
            font-size: 18px;
        }

        hr {
            margin: 40px 0;
            border: none;
            border-top: 1px solid #d0d0d0;
        }

        .person-inputs {
            margin-top: 18px;
            padding: 18px;
            border: 1px dashed #ccc;
            border-radius: var(--border-radius);
            background-color: #fafafa;
        }

        .person-row {
            display: flex;
            gap: 12px;
            margin-bottom: 14px;
            align-items: center;
            padding: 12px;
            background-color: var(--bg-secondary);
            border-radius: 10px;
            border-left: 3px solid var(--accent-blue);
        }

        .person-row input[type="text"] {
            flex: 4;
            padding: 16px;
            font-size: 17px;
            min-width: 220px;
        }

        .person-row input[type="date"] {
            flex: 2;
            padding: 16px;
            font-size: 17px;
        }

        .remove-person {
            background-color: var(--accent-red);
            color: white;
            border: none;
            border-radius: 50%;
            width: 32px;
            height: 32px;
            font-size: 18px;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            flex-shrink: 0;
            margin-left: 8px;
            box-shadow: 0 2px 6px rgba(0, 0, 0, 0.1);
            transition: transform 0.2s, background-color 0.2s;
        }

        .remove-person:hover {
            background-color: #c0392b;
            transform: scale(1.1);
        }

        .btn-add-person {
            background-color: #9b59b6;
            margin-top: 18px;
            width: 100%;
            font-size: 17px;
        }

        .btn-add-person:hover {
            background-color: #8e44ad;
        }

        .person-label {
            font-size: 14px;
            color: var(--text-secondary);
            margin-bottom: 10px;
            font-style: italic;
        }

        /* ICONOS EN OPERACIONES — SOLO ÍCONO + RESULTADO */
        .result-icon {
            font-size: 20px;
            margin-right: 12px;
            font-weight: bold;
            color: var(--accent-blue);
            vertical-align: middle;
        }

        .result-operation {
            display: flex;
            align-items: center;
            margin-bottom: 10px;
            font-size: 18px;
            gap: 10px;
        }

        /* 🔥 ICONO FLOTANTE Y NOMBRE JUNTOS — ESQUINA SUPERIOR DERECHA */
        .floating-container {
            position: fixed;
            top: 20px;
            right: 20px;
            z-index: 1000;
            display: flex;
            flex-direction: column;
            align-items: center;
            opacity: 0;
            pointer-events: none;
            animation: floatUp 0.5s ease-out;
        }

        .floating-container.show {
            opacity: 1;
        }

        .floating-icon {
            font-size: 40px;
            margin-bottom: 4px;
        }

        .floating-name {
            font-size: 14px;
            color: #555;
            font-weight: 500;
            letter-spacing: -0.2px;
            text-align: center;
            font-family: 'Segoe UI', sans-serif;
            animation: fadeInText 0.3s ease-out 0.2s both;
        }

        @keyframes floatUp {
            from {
                transform: translateY(20px) rotate(5deg);
                opacity: 0;
            }
            to {
                transform: translateY(0) rotate(0deg);
                opacity: 1;
            }
        }

        @keyframes fadeInText {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        .floating-container.fade-out {
            opacity: 0;
            transition: opacity 1.5s ease-out;
        }

        /* Animación de entrada suave */
        .section, .person-row {
            opacity: 0;
            transform: translateY(10px);
            animation: fadeInUp 0.6s ease forwards;
        }

        @keyframes fadeInUp {
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        /* ========================= */
        /* 📝 TRES CUADROS PARA ANOTAR NÚMEROS — SOLO VISUALES, SIN INTERACCIÓN CON LA CALCULADORA */
        /* ========================= */
        .note-section {
            margin-bottom: 40px;
        }

        .note-title {
            font-weight: 600;
            color: #333;
            margin-bottom: 15px;
            font-size: 18px;
            text-align: center;
        }

        .note-inputs {
            display: flex;
            gap: 15px;
            margin-bottom: 20px;
            flex-wrap: wrap;
            justify-content: center;
        }

        .note-box {
            flex: 1;
            min-width: 140px;
            padding: 16px;
            border: 1px solid #e0e0e0;
            border-radius: 10px;
            background-color: #f9f9f9;
            text-align: center;
            font-size: 18px;
            color: #333;
            font-family: 'Segoe UI', sans-serif;
            resize: none;
            height: 70px;
            line-height: 1.5;
            overflow: auto;
            box-shadow: 0 1px 4px rgba(0,0,0,0.05);
            outline: none;
        }

        .note-box:focus {
            border-color: #d0d0d0;
            background-color: #f0f0f0;
        }

        /* ========================= */
        /* CALCULADORA — AL FINAL DE TODO */
        /* ========================= */
        .calculator {
            background-color: var(--card-bg);
            border-radius: var(--border-radius);
            box-shadow: var(--shadow);
            padding: 28px;
            margin-bottom: 40px;
            border: 1px solid rgba(0,0,0,0.05);
            max-width: 350px;
            margin-left: auto;
            margin-right: auto;
            cursor: pointer;
        }

        .display {
            font-size: 28px;
            font-weight: 500;
            text-align: right;
            padding: 15px;
            background-color: #f8f8f8;
            border: 1px solid #ddd;
            border-radius: 8px;
            margin-bottom: 15px;
            min-height: 40px;
            font-family: 'Segoe UI', sans-serif;
            overflow-x: auto;
            white-space: nowrap;
            color: #333;
        }

        .buttons {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 10px;
        }

        .btn {
            padding: 16px;
            font-size: 18px;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            transition: background-color 0.2s, transform 0.1s;
            font-family: 'Segoe UI', sans-serif;
            font-weight: 500;
        }

        .btn:hover {
            transform: translateY(-1px);
        }

        .btn:active {
            transform: translateY(0);
        }

        .btn-operator {
            background-color: #4a90e2;
            color: white;
        }

        .btn-number {
            background-color: #f0f0f0;
            color: #333;
        }

        .btn-function {
            background-color: #e0e0e0;
            color: #333;
        }

        .btn-equals {
            background-color: #4a90e2;
            color: white;
            grid-column: span 2;
        }

        .btn-clear, .btn-backspace {
            background-color: #e74c3c;
            color: white;
        }

        /* Responsive */
        @media (max-width: 600px) {
            h1 {
                font-size: clamp(24px, 5vw, 32px);
                padding: 0 12px;
            }
            .note-inputs {
                flex-direction: column;
                gap: 10px;
            }
            .note-box {
                min-width: 100%;
                height: 60px;
            }
            .calculator {
                max-width: 100%;
                margin-left: 0;
                margin-right: 0;
            }
            .display {
                font-size: 24px;
                padding: 12px;
            }
            .btn {
                padding: 14px;
                font-size: 16px;
            }
            .floating-container {
                top: 15px;
                right: 15px;
            }
            .floating-icon {
                font-size: 32px;
            }
            .floating-name {
                font-size: 13px;
            }
        }
    </style>
</head>
<body>
    <h1>📊 Calculadora Rápida</h1>

    <!-- Sección: Porcentaje -->
    <div class="section" id="porcentaje-section">
        <h2>📈 Porcentaje (Aumento y Disminución)</h2>
        <label for="valor-base">Valor base:</label>
        <input type="number" id="valor-base" placeholder="Ej: 100" step="any">

        <label for="porcentaje">Porcentaje (%):</label>
        <input type="number" id="porcentaje" placeholder="Ej: 15" step="any">

        <button onclick="calcularPorcentaje()">Calcular</button>

        <div id="resultado-porcentaje" class="result"></div>
    </div>

    <!-- Sección: Edad con nombres -->
    <div class="section" id="edad-section">
        <h2>🎂 Calcular Edad por Persona (Hasta 5 - Opcional)</h2>
        <p class="person-label">Ingresa nombre y fecha de nacimiento. ¡No necesitas llenar todos!</p>

        <div id="personas-container">
            <div class="person-inputs">
                <div class="person-row">
                    <input type="text" class="nombre-persona" placeholder="Nombre (opcional)" />
                    <input type="date" class="fecha-nacimiento" placeholder="Fecha de nacimiento" />
                    <button class="remove-person" onclick="removerPersona(this)">✕</button>
                </div>
            </div>
        </div>

        <button class="btn-add-person" onclick="agregarPersona()">➕ Agregar otra persona</button>

        <button onclick="calcularTodasLasEdades()">Calcular Edades de Todas las Personas</button>

        <div id="resultado-edades" class="result"></div>
    </div>

    <!-- Sección: Operaciones Matemáticas -->
    <div class="section" id="operaciones-section">
        <h2>➕➖✖️➗ Suma, Resta, Multiplicación y División</h2>
        <label for="numero1">Primer número:</label>
        <input type="number" id="numero1" placeholder="Ej: 10" step="any">

        <label for="numero2">Segundo número:</label>
        <input type="number" id="numero2" placeholder="Ej: 5" step="any">

        <button onclick="calcularOperaciones()">Calcular Todas las Operaciones</button>

        <div id="resultado-operaciones" class="result"></div>
    </div>

    <!-- 📝 TRES CUADROS PARA ANOTAR NÚMEROS — SOLO VISUALES, SIN INTERACCIÓN CON LA CALCULADORA -->
    <div class="section note-section">
        <h2 class="note-title">📝 Referencias Visuales</h2>
        <div class="note-inputs">
            <textarea class="note-box" placeholder="Ej: Precio de producto A"></textarea>
            <textarea class="note-box" placeholder="Ej: Tasa de interés 19%"></textarea>
            <textarea class="note-box" placeholder="Ej: Edad de Juan"></textarea>
        </div>
    </div>

    <!-- 🔢 CALCULADORA — AL FINAL DE TODO -->
    <div class="section">
        <h2>🧮 Calculadora</h2>
        <div class="calculator">
            <div class="display" id="calculator-display">0</div>
            <div class="buttons">
                <button class="btn btn-function" onclick="clearDisplay()">C</button>
                <button class="btn btn-function" onclick="backspace()">⌫</button>
                <button class="btn btn-function" onclick="percentage()">%</button>
                <button class="btn btn-operator" onclick="setOperator('/')">÷</button>

                <button class="btn btn-number" onclick="appendNumber('7')">7</button>
                <button class="btn btn-number" onclick="appendNumber('8')">8</button>
                <button class="btn btn-number" onclick="appendNumber('9')">9</button>
                <button class="btn btn-operator" onclick="setOperator('*')">×</button>

                <button class="btn btn-number" onclick="appendNumber('4')">4</button>
                <button class="btn btn-number" onclick="appendNumber('5')">5</button>
                <button class="btn btn-number" onclick="appendNumber('6')">6</button>
                <button class="btn btn-operator" onclick="setOperator('-')">−</button>

                <button class="btn btn-number" onclick="appendNumber('1')">1</button>
                <button class="btn btn-number" onclick="appendNumber('2')">2</button>
                <button class="btn btn-number" onclick="appendNumber('3')">3</button>
                <button class="btn btn-operator" onclick="setOperator('+')">+</button>

                <button class="btn btn-number" onclick="appendNumber('0')">0</button>
                <button class="btn btn-number" onclick="appendDecimal()">.</button>
                <button class="btn btn-equals" onclick="calculate()">=</button>
            </div>
        </div>
    </div>

    <!-- 🔥 ICONO FLOTANTE Y NOMBRE JUNTOS — ESQUINA SUPERIOR DERECHA -->
    <div id="dani-float" class="floating-container">
        <div class="floating-icon">😎</div>
        <div class="floating-name">Dani Lucero</div>
    </div>

    <script>
        // =========================
        // CALCULADORA TIPO WINDOWS — AÍSLADA POR COMPLETO
        // =========================

        let currentInput = '0';
        let previousInput = '';
        let operation = null;
        let resetScreen = false;

        const display = document.getElementById('calculator-display');

        function updateDisplay() {
            display.textContent = currentInput;
        }

        function appendNumber(number) {
            if (currentInput === '0' || resetScreen) {
                currentInput = number;
                resetScreen = false;
            } else {
                currentInput += number;
            }
            updateDisplay();
        }

        function appendDecimal() {
            if (resetScreen) {
                currentInput = '0.';
                resetScreen = false;
            } else if (!currentInput.includes('.')) {
                currentInput += '.';
            }
            updateDisplay();
        }

        function setOperator(op) {
            if (operation !== null) calculate();

            previousInput = currentInput;
            operation = op;
            resetScreen = true;
        }

        function calculate() {
            if (operation === null || previousInput === '') return;

            const prev = parseFloat(previousInput);
            const current = parseFloat(currentInput);

            let result;
            switch (operation) {
                case '+': result = prev + current; break;
                case '-': result = prev - current; break;
                case '*': result = prev * current; break;
                case '/': result = prev / current; break;
                default: return;
            }

            currentInput = result.toString();
            operation = null;
            previousInput = '';
            resetScreen = true;
            updateDisplay();
        }

        function clearDisplay() {
            currentInput = '0';
            previousInput = '';
            operation = null;
            resetScreen = false;
            updateDisplay();
        }

        function backspace() {
            if (currentInput.length === 1 || (currentInput.length === 2 && currentInput.startsWith('-'))) {
                currentInput = '0';
            } else {
                currentInput = currentInput.slice(0, -1);
            }
            updateDisplay();
        }

        function percentage() {
            currentInput = (parseFloat(currentInput) / 100).toString();
            updateDisplay();
        }

        // =========================
        // TECLADO NUMÉRICO — SOLO ACTIVO DENTRO DEL CONTENEDOR DE LA CALCULADORA
        // =========================
        const calculatorContainer = document.querySelector('.calculator');
        
        calculatorContainer.addEventListener('keydown', (e) => {
            if (e.target.closest('.calculator') !== calculatorContainer) return;

            const key = e.key;

            if (/^[0-9]$/.test(key)) {
                e.preventDefault();
                appendNumber(key);
            }
            if (key === '.' || key === ',') {
                e.preventDefault();
                appendDecimal();
            }
            if (key === '+') {
                e.preventDefault();
                setOperator('+');
            }
            if (key === '-') {
                e.preventDefault();
                setOperator('-');
            }
            if (key === '*') {
                e.preventDefault();
                setOperator('*');
            }
            if (key === '/') {
                e.preventDefault();
                setOperator('/');
            }
            if (key === 'Enter') {
                e.preventDefault();
                calculate();
            }
            if (key === 'Escape') {
                e.preventDefault();
                clearDisplay();
            }
            if (key === 'Backspace') {
                e.preventDefault();
                backspace();
            }
            if (key === '%') {
                e.preventDefault();
                percentage();
            }
        });

        calculatorContainer.addEventListener('click', () => {
            calculatorContainer.focus();
        });

        // =========================
        // FLUJO DE TECLADO INTELIGENTE — PORCENTAJE Y OPERACIONES
        // =========================

        // 1. Porcentaje: Valor base → Enter → pasa a Porcentaje
        const valorBase = document.getElementById("valor-base");
        const porcentaje = document.getElementById("porcentaje");

        valorBase.addEventListener('keydown', (e) => {
            if (e.key === 'Enter') {
                e.preventDefault();
                porcentaje.focus(); // ¡Pasa al siguiente campo!
            }
        });

        // 2. Porcentaje: Porcentaje → Enter → calcula
        porcentaje.addEventListener('keydown', (e) => {
            if (e.key === 'Enter') {
                e.preventDefault();
                calcularPorcentaje();
            }
        });

        // 3. Operaciones: Primer número → Enter → pasa a Segundo número
        const num1 = document.getElementById("numero1");
        const num2 = document.getElementById("numero2");

        num1.addEventListener('keydown', (e) => {
            if (e.key === 'Enter') {
                e.preventDefault();
                num2.focus(); // ¡Pasa al siguiente campo!
            }
        });

        // 4. Operaciones: Segundo número → Enter → calcula
        num2.addEventListener('keydown', (e) => {
            if (e.key === 'Enter') {
                e.preventDefault();
                calcularOperaciones();
            }
        });

        // =========================
        // ENTER EN LAS OTRAS SECCIONES — GLOBAL, PERO CONTEXTUAL
        // =========================
        document.addEventListener('keydown', (e) => {
            if (e.key !== 'Enter') return;

            // Edades: cualquier campo → Enter → calcula todas
            const edadInputs = document.querySelectorAll('#edad-section input');
            if (Array.from(edadInputs).some(input => input === document.activeElement)) {
                e.preventDefault();
                calcularTodasLasEdades();
                return;
            }
        });

        // =========================
        // FUNCIONES EXISTENTES (NO MODIFICAR)
        // =========================

        function calcularPorcentaje() {
            const valor = parseFloat(document.getElementById("valor-base").value);
            const porcentaje = parseFloat(document.getElementById("porcentaje").value);

            if (isNaN(valor) || isNaN(porcentaje)) {
                document.getElementById("resultado-porcentaje").innerText = "❌ Por favor ingresa valores válidos.";
                return;
            }

            const aumento = valor + (valor * porcentaje / 100);
            const disminucion = valor - (valor * porcentaje / 100);

            const resultadoHTML = `
                ✅ Valor original: ${valor}<br>
                🔺 Aumento ${porcentaje}%: ${aumento.toFixed(2)}<br>
                🔻 Disminución ${porcentaje}%: ${disminucion.toFixed(2)}
            `;
            document.getElementById("resultado-porcentaje").innerHTML = resultadoHTML;

            mostrarIconoFlotante();
        }

        function agregarPersona() {
            const container = document.getElementById("personas-container");
            if (container.querySelectorAll('.person-row').length >= 5) {
                alert("⚠️ Máximo 5 personas permitidas.");
                return;
            }

            const personRow = document.createElement('div');
            personRow.className = 'person-row';
            personRow.innerHTML = `
                <input type="text" class="nombre-persona" placeholder="Nombre (opcional)" />
                <input type="date" class="fecha-nacimiento" placeholder="Fecha de nacimiento" />
                <button class="remove-person" onclick="removerPersona(this)">✕</button>
            `;
            container.appendChild(personRow);

            setTimeout(() => {
                personRow.style.opacity = "1";
                personRow.style.transform = "translateY(0)";
            }, 10);
        }

        function removerPersona(button) {
            const row = button.closest('.person-row');
            row.remove();
        }

        function calcularTodasLasEdades() {
            const personas = document.querySelectorAll('.person-row');
            let resultados = "";

            if (personas.length === 0) {
                document.getElementById("resultado-edades").innerText = "❌ No hay personas ingresadas.";
                return;
            }

            let contador = 1;

            personas.forEach((row, index) => {
                const nombreInput = row.querySelector('.nombre-persona').value.trim();
                const fechaInput = row.querySelector('.fecha-nacimiento').value;

                if (!fechaInput) return;

                const fechaNac = new Date(fechaInput);
                const hoy = new Date();

                if (isNaN(fechaNac.getTime())) return;

                let edad = hoy.getFullYear() - fechaNac.getFullYear();
                const mes = hoy.getMonth() - fechaNac.getMonth();
                const dia = hoy.getDate() - fechaNac.getDate();

                if (mes < 0 || (mes === 0 && dia < 0)) edad--;

                const nombre = nombreInput || `Persona ${contador}`;
                contador++;

                const resultadoTexto = `👤 La edad de ${nombre} es ${edad} años.`;
                const copyButton = `<button class="copy-btn" onclick="copiarAlPortapapeles('${resultadoTexto}')">📋 Copiar</button>`;

                resultados += `${resultadoTexto} ${copyButton}\n`;
            });

            if (resultados.trim() === "") {
                document.getElementById("resultado-edades").innerText = "❌ No se encontraron personas con fecha de nacimiento válida.";
            } else {
                document.getElementById("resultado-edades").innerHTML = resultados;
            }

            mostrarIconoFlotante();
        }

        function copiarAlPortapapeles(texto) {
            navigator.clipboard.writeText(texto).then(() => {
                alert("✅ Copiado al portapapeles:\n" + texto);
            }).catch(err => {
                alert("❌ No se pudo copiar: " + err);
            });
        }

        function calcularOperaciones() {
            const num1 = parseFloat(document.getElementById("numero1").value);
            const num2 = parseFloat(document.getElementById("numero2").value);

            if (isNaN(num1) || isNaN(num2)) {
                document.getElementById("resultado-operaciones").innerHTML = "<span style='color: #e74c3c;'>❌ Ingresa dos números válidos.</span>";
                return;
            }

            const suma = num1 + num2;
            const resta = num1 - num2;
            const multiplicacion = num1 * num2;
            const division = num2 !== 0 ? (num1 / num2).toFixed(4) : "❌ No se puede dividir por cero";

            document.getElementById("resultado-operaciones").innerHTML = `
                <div class="result-operation"><span class="result-icon">➕</span>${suma.toFixed(2)}</div>
                <div class="result-operation"><span class="result-icon">➖</span>${resta.toFixed(2)}</div>
                <div class="result-operation"><span class="result-icon">✖️</span>${multiplicacion.toFixed(2)}</div>
                <div class="result-operation"><span class="result-icon">➗</span>${division}</div>
            `;

            mostrarIconoFlotante();
        }

        function mostrarIconoFlotante() {
            const container = document.getElementById("dani-float");
            container.classList.remove("fade-out");
            void container.offsetWidth;
            container.classList.add("show");

            setTimeout(() => {
                container.classList.add("fade-out");
                setTimeout(() => {
                    container.classList.remove("show");
                }, 1500);
            }, 3000);
        }

        // Inicializar pantalla
        updateDisplay();
    </script>
</body>
</html>
