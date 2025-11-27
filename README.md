#include <stdio.h>

int main() {
    int operacao;
    float num1, num2, resultado;

    // Exibe o menu de operações
    printf("Escolha a operação desejada:\n");
    printf("1 - Soma\n");
    printf("2 - Subtracao\n");
    printf("3 - Multiplicacao\n");
    printf("4 - Divisao\n");
    printf("Digite o numero da operacao: ");
    scanf("%d", &operacao);

    // Recebe os dois números
    printf("Digite o primeiro numero: ");
    scanf("%f", &num1);
    printf("Digite o segundo numero: ");
    scanf("%f", &num2);

    // Executa a operação escolhida
    switch (operacao) {
        case 1:  // Soma
            resultado = num1 + num2;
            break;
        case 2:  // Subtração
            resultado = num1 - num2;
            break;
        case 3:  // Multiplicação
            resultado = num1 * num2;
            break;
        case 4:  // Divisão
            if (num2 != 0)
                resultado = num1 / num2;
            else {
                printf("Erro: divisao por zero!\n");
                return 1;
            }
            break;
        default:
            printf("Operacao invalida!\n");
            return 1;
    }

    // Exibe o resultado com 1 casa decimal
    printf("Resultado: %.1f\n", resultado);

    return 0;
}
