#include <stdio.h>
#include <stdlib.h>
#include <time.h>

int saglik = 100;
int enerji = 100;
int yemekSayisi = 0;
int siginakVar = 0;
char komut;

void durumuGoster() {
    printf("\n Mevcut Durum \n");
    printf("Saglik: %d/100\n", saglik);
    printf("Enerji: %d/100\n", enerji);
    printf("Yemek: %d adet\n", yemekSayisi);
    printf("Siginak: %s\n", (siginakVar == 1) ? "Bulundu" : "Yok"); 
}

int main() {
    srand(time(NULL));

    printf(" Hayatta Kalma Simulatoru \n");
    printf("Amaciniz hayatta kalmak ve siginak bulmak.\n");

    int i; 

    do {
        durumuGoster(); 
        
        if (saglik <= 0) {
            printf("\n!!! Sagligin 0'in altina dustu. Hayatta kalamadin... OYUN SONU !!!\n");
            break;
        }

        printf("\nKomut girin (A: Avlan, S: Siginak Ara, R: Dinlen, E: Envanter, F: Tehlike, P: Sifre, X: Cikis): ");
        scanf(" %c", &komut);

        if (komut >= 'a' && komut <= 'z') {
            komut = komut - 32;
        }

        switch (komut) {
            case 'A': 
                enerji = enerji - 20;
                printf("Avlanmaya basladin. 20 Enerji kaybettin. Yeni enerji: %d\n", enerji);

                int avlanmaSans = rand() % 100;
                
                if (enerji > 30 && avlanmaSans > 50) { 
                    yemekSayisi = yemekSayisi + 1; 
                    printf("Tebrikler! Bir miktar yemek buldun.\n");
                } 
                else if (enerji <= 30 || avlanmaSans > 80) { 
                    int yaralanma = rand() % 15 + 5;
                    saglik = saglik - yaralanma;    
                    printf("Maalesef avlanirken yaralandin. %d Saglik kaybettin.\n", yaralanma);
                } 
                else {
                    printf("Avlanma basarisiz oldu. Yemek bulamadin.\n");
                }
                break;

            case 'S': 
                printf("Siginak aramaya basladin...\n");
                int aramaSans = rand() % 100;

                if (siginakVar == 1) { 
                    printf("Zaten bir siginak buldun. Yeni bir arama yapmaya gerek yok.\n");
                } 
                else if ((enerji >= 70) || (yemekSayisi > 0 && aramaSans > 60)) { 
                    siginakVar = 1; 
                    printf("!!! Harika! Guvenli bir siginak buldun. Artik daha guvendesin. !!!\n");
                } 
                else {
                    printf("Aramalarin sonucsuz kaldi. Siginak bulamadin.\n");
                }
                break;

            case 'R': 
                printf("Dinlenmeye basladin...\n");

                enerji = enerji + 30;
                saglik = saglik + 10;
                printf("Enerjin 30 artti, Sagligin 10 artti.\n");

                if (enerji > 100) {
                    enerji = 100;
                }
                if (saglik > 100) {
                    saglik = 100;
                }
                printf("Yeni Enerji: %d, Yeni Saglik: %d\n", enerji, saglik);
                break;
            
            case 'E': 
                printf("\n--- ENVANTER ---\n");
                printf("Yemek Sayisi: %d\n", yemekSayisi);
                printf("Siginak Durumu: %s\n", (siginakVar == 1) ? "Var" : "Yok");
                printf("----------------\n");
                break;

            case 'F': 
                printf("\n!!! BÖLGEDE TEHLIKE DALGASI BAŞLADI !!!\n");

                for (i = 1; i <= 3; i++) { 
                    printf("Tur %d \n", i);
                    int tehlikeTuru = rand() % 10;
                    
                    if (enerji >= 70 && tehlikeTuru < 4) { 
                        printf("Tehlikeden basariyla kactin!\n");
                    } 
                    else {
                        int hasar = rand() % 20 + 5;
                        saglik = saglik - hasar;    
                        enerji = enerji - 5;        
                        printf("Vuruldun! %d Saglik ve 5 Enerji kaybettin.\n", hasar);
                    }

                    if (saglik <= 0) {
                        break;
                    }
                }
                printf("Tehlike serisi sona erdi.\n");
                break;

            case 'P': 
                printf("\n--- Sifreli Kapi Engeli ---\n");
                char gizliSifre = 'Z';
                char girilenSifre;
                
                do {
                    printf("Engeli asmak icin gizli karakteri girin (Ipucu: Son harf): ");
                    scanf(" %c", &girilenSifre);
                    
                    if (girilenSifre >= 'a' && girilenSifre <= 'z') {
                        girilenSifre = girilenSifre - 32;
                    }
                    
                    if (girilenSifre != gizliSifre) {
                        printf("Yanlis karakter. Tekrar dene.\n");  
                    }
                } while (girilenSifre != gizliSifre); 

                printf("!!! TEBRIKLER! Sifreli engeli astin ve guvenli bölgeye ulastin. !!!\n");
                enerji = enerji + 10;
                saglik = saglik + 5;
                break;

            case 'X': 
                printf("Simulasyon sona eriyor...\n");
                break;

            default: 
                printf("Gecersiz komut. Lutfen A, S, R, E, F, P veya X kullanin.\n");
                break;
        }

    } while (komut != 'X'); 
     printf("\n--- OYUN KAPATILDI ---\n");
    return 0;
}
    printf("\n--- OYUN KAPATILDI ---\n");
    return 0;
}
