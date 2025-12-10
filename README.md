#include <stdio.h>
#include <math.h>

double Y(double x) {
    return sqrt(1 + x) - 1 - x / 2;
}

double S(double x, double epsilon, int* iteraziy) {
    double summa = 0.0;
    double chlen_ryada = 0.0;
    double chislitel = 1.0;
    double znamenatel = 2.0;

    int k = 2;
    *iteraziy = 0;

    while (1) {
        if (k > 2) {
            chislitel *= (2 * k - 3);
        }
        znamenatel *= (2 * k - 2) * (2 * k);
        chlen_ryada = ((k % 2 == 0) ? -1.0 : 1.0) *
            chislitel / znamenatel *
            pow(x, k);

        summa += chlen_ryada;
        (*iteraziy)++;

        if (fabs(chlen_ryada) < epsilon) {
            break;
        }

        if (*iteraziy > 1000) {
            printf("limit iteraziy (1000)\n");
            break;
        }
        k++;
    }
    return summa;
}

int main() {
    double a ,b, h;
    double x;
    double epsilon = 0.01;
    int iteraziy;
    int result;

    printf("==============================================\n");
    printf("tabliza znacheniy funkziy Y(x) i S(x)\n");
    printf("Y(x) = sqrt(1+x) - 1 - x/2\n");
    printf("S(x) = ryad: -x^2/(2*4) + 3x^3/(2*4*6) + ...\n");
    printf("Tochnost' vuchesleniy dlya S(x): %.2f\n", epsilon);
    printf("==============================================\n\n");


    printf("Vvedi nachalo intervala A: ");
    result = scanf_s("%lf", &a);
    if (result !=1){
        printf("Vvedi normal'noe chislo!(ispol'zuy znachenie po umolchaniy: a=0 \n");
        return 1;
    }

    printf("VVedi konez intervala B: ");
    result = scanf_s("%lf", &b);
    if(result !=1){
        printf("Vvedi normal'noe chislo!(ispol'zuy znachenie po umolchaniy: b=1.0 \n");
        return 1;
    }

    if (b <= a) {
        printf("A dolzno but' men'she B!\n");
        return 1;
    }

    printf("Vvedi shag H: ");
    if (scanf_s("%lf", &h) != 1) {
        printf("Vvedi normal'noe chislo!(ispol'zuy znachenie po umolchaniy: h=0.1 \n");
        h = 0.1;
    }

    if (h <= 0) {
        printf("H strogo polozitelnuy!\n");
        return 1;
    }

    printf("\n");
    printf("===================================================================\n");
    printf("    x     ||     Y(x)     ||     S(x)     || iteraziy || raznost ||\n");
    printf("===================================================================\n");


    for (x = a; x <= b + 1e-10; x += h) {
        if (x < -1.0) {
            printf("%9.3f |  ne verno: x < -1\n", x);
            continue;
        }

        double y_v = Y(x);
        double s_v = S(x, epsilon, &iteraziy);
        double raznost = fabs(y_v - s_v);
        printf("%9.3f || %12.6f || %12.6f || %8d || %10.6f\n",
            x, y_v, s_v, iteraziy, raznost);
    }
    printf("===================================================================\n");
    return 0;
}
