    <template>
    <div class="calculator">
        <input
        type="number"
        v-model.number="num1"
        placeholder="Digite o primeiro número"
        />

        <select v-model="operacao" aria-label="Operação">
        <option value="soma">Soma (+)</option>
        <option value="subtracao">Subtração (−)</option>
        <option value="multiplicacao">Multiplicação (×)</option>
        <option value="divisao">Divisão (÷)</option>
        </select>

        <input
        type="number"
        v-model.number="num2"
        placeholder="Digite o segundo número"
        />

        <div class="resultado">
        Resultado: <strong>{{ resultadoDisplay }}</strong>
        </div>
    </div>
    </template>

    <script>
    export default {
    name: 'Calculator',
    data() {
        return {
        num1: 0,
        num2: 0,
        operacao: 'soma'
        }
    },
    computed: {
        // resultado numérico interno (ou mensagem em caso de erro)
        resultado() {
        const a = Number(this.num1) || 0
        const b = Number(this.num2) || 0

        switch (this.operacao) {
            case 'soma':
            return a + b
            case 'subtracao':
            return a - b
            case 'multiplicacao':
            return a * b
            case 'divisao':
            if (b === 0) return null
            return a / b
            default:
            return 0
        }
        },
        // formato para exibir
        resultadoDisplay() {
        if (this.operacao === 'divisao' && (this.num2 === 0 || Number(this.num2) === 0)) {
            return 'Erro: divisão por 0'
        }
        if (typeof this.resultado === 'number') {
            // mostrar até 6 casas significativas sem notação exponencial
            return Number.isInteger(this.resultado) ? this.resultado : this.resultado.toFixed(6).replace(/\.?0+$/,'')
        }
        return this.resultado
        }
    }
    }
    </script>

    <style scoped>
    .calculator {
    display: flex;
    gap: 12px;
    justify-content: center;
    align-items: center;
    flex-wrap: wrap;
    margin-top: 16px;
    }
    input, select {
    padding: 8px 10px;
    font-size: 16px;
    border-radius: 8px;
    border: 1px solid #ccc;
    min-width: 180px;
    }
    .resultado {
    width: 100%;
    margin-top: 16px;
    font-size: 18px;
    color: #0b5cff;
    }
    </style>
