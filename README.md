# Divertidamente
## Objetivo
>O objetivo desse projeto era criar um programa usando os comandos `If/else` para criar as condições pedidas no exercício:
1. **Se** a Riley fizesse amigos para cada amigo Alegria recebe 10 pontos **se não** Tristeza recebe 30 pontos
2. O usuário tem que escrever 3 notas, que são as notas que a Riley tirou nas provas, o programa calcula a média e **se** a média for maior que 7 aprovada e alegria recebe 50 pontos, **se não** reprovada e Tristeza recebe 50 pontos
3. O usuário tem que digitar quantos algoritmos a Riley resolveu e quantos não resolveu, para cada algoritmo resolvido Alegria recebe 10, e para cada algoritmo não resolvido Tristeza recebe 10.
4. Os pontos da Alegria e Tristeza são comparados no final, **se** Alegria for maior aparece a seguinte mensagem: "A mudança para a nova cidade foi uma experiência incrível para a Riley." **Se não** se Tristeza for maior que Alegria, aparece a seguinte mensagem: A mudança para a nova cidade foi uma experiência desagradável para a Riley.

---

## Lógica utilizada

1. Criei variaveis com o nome de `Alegria/Tristeza` e apliquei valor de 0 nelas, pois estão esperando os valores
2. Começo perguntando se ela fez amizades ou não e dou opção ao usuário
3. Se sim, o programa pergunta quantas amizades
4. Se não o programa só atribui os 30 pontos para `Tristeza`
5. O usúario coloca quantas amizades, o programa multiplica por 10 e atribui o valor para Alegria
6. Pergunto para o usúario quanto ela tirou nas 3 provas separadamente
7. O programa faz a soma das tres notas e divide por dois, calculando assim a média
8. Se a média for maior ou igual a 7 o programa responde aprovado e atribui 50 pontos para `Alegria`
9. Se não o programa responde reprovado e atribui 50 pontos para `Tristeza`
10. Pergunto para o usúario quantos algoritmos ela resolveu e quantos não resolveu separadamente
11. Dado o valor de algoritmos resolvidos o programa multiplica por 10 e atribui em `Alegria`
12. Dado o valor de algoritmos não resolvidos o programa multiplica por 10 e atribui em `Tristeza`
13. No final o programa faz a comparação das atribuições feitas nas variaveis `Alegria/Tristeza`
14. Se `Alegria` for maior o programa entrega uma resposta positiva
15. Se `Tristeza` for maior o programa entrega uma resposta negativa

---

>Para a resolução das atividades utilizei a linguagem Java.

---

## Programa

```Java

import java.util.Scanner;

public class Divertidamente{
    public static void main(String[] args) {
        Scanner amz = new Scanner(System.in);
       System.out.println("A Riley fez novas amizades?: \n 1.Sim \n 2.Não");
        int flz= amz.nextInt();
        int alegria = 0;
        int tristeza=0;
        if(flz==1){
System.out.println("Quantas amizades ela fez?:");
int alg = amz.nextInt();
alegria=alg * 10;
System.out.println("A Riley fez " + alg + " amizades, alegria recebe " + alegria + " pontos");

        }else{
            tristeza=30;
            System.err.println("A riley não fez nenhuma amizade,tristeza recebe " + tristeza + " pontos");
        }
int media;
System.err.println("Quantos pontos a Riley fez na prova A1?:");
int A1=amz.nextInt();
System.err.println("Quantos pontos a Riley fez na prova A2?");
int A2=amz.nextInt();
System.err.println("Quantos pontos a Riley fez na prova A3?");
int A3=amz.nextInt();
media=(A1+A2+A3)/2;
System.out.println("A media da Riley foi: "+media);
if(media>=7){
    alegria+=50;
    System.out.println("Aprovada! \n Alegria recebe 50 pontos\n" + alegria);

}else{
    tristeza+=50;
    System.out.println("A Riley não conseguiu a média, tristeza recebe 50 pontos");
}
int resvd1;
int nresvd1;

System.out.println("De 10 algoritmos quantos a Riley conseguiu resolver?:");
int resvd=amz.nextInt();
System.out.println("Quantos ela não resolveu?");
int nresvd=amz.nextInt();
resvd1=resvd*10;
nresvd1=nresvd*10;
alegria+=resvd1;
tristeza+=nresvd1;

System.out.println("A Riley realizou " + resvd +" algoritmos e não realizou " + nresvd + " para cada algoritmo resolvido 10 pontos para alegria e para cada algoritmo não resolvido tristeza recebe 10 pontos");

if(alegria>tristeza){
    System.out.println("A mudança para a nova cidade foi uma experiência incrível para a Riley.");
}else{
    System.out.println("A mudança para a nova cidade foi uma experiência desagradável para a Riley.");
}


    }
}

```
---



