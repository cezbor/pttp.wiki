# PTTP(U) — Plain Text Transfer Protocol Unsafe

Celem projektu jest zaimplementowanie protokołu PTTP i PTTPU. Projekt składa się z dwóch programów – klienta i serwera. Protokół umożliwia przesyłanie plików z serwera do klienta. 
Przesyłanie plików jest możliwe na dwa sposoby: 

1.	przesyłanie za pomocą tekstu jawnego (PTTP)
2.	przesyłanie w postaci zakodowanej za pomocą algorytmu Base64 (PTTPU)


## PTTP:
Jeśli klient wyśle żądanie w postaci:
> GET /ścieżka/plik PTTP/1.0

Serwer odeśle żądany plik w postaci tekstowej zakończony ciągiem:
```<<PTTP END>>``` 


Jeśli klient wyśle żądanie w postaci: 
> GET /ścieżka/ PTTP/1.0

lub
> GET /ścieżka PTTP/1.0

Serwer odeśle listę plików i podkatalogów z żądanego katalogu również zakończoną ciągiem:``` <<PTTP END>>```

## PTTPU:
Żądania i odpowiedzi są takie same jak w protokole PTTP, ale dodatkowo przed wysłaniem zakodowane za pomocą algorytmu Base64

Klient otrzymał interfejs graficzny, który pozwala na:
- pobranie pliku lub listy plików za pomocą adresu URL:
    * ```pttp://host/ścieżka/plik```
    * ```pttpu://host/ścieżka/plik```

- pobranie pliku lub listu plików po uzupełnieniu pól:
    * wybór protokołu (PTTP lub PTTPU)
    * wpisanie hosta (adres IP)
    * wpisanie ścieżki do pliku lub katalogu

Serwer nasłuchuje na połączenia od klientów na dwóch stałych portach. Jednym do obsługi PTTP a drugim do PTTPU. 
- połączenia są realizowane za pomocą protokołu TCP
- pliki są przesyłane z wykorzystaniem zestawu znaków w standardzie unicode
- udostępniany katalog może zostać zdefiniowany jako parametr przy uruchamianiu serwera

Projekt składa się z 2 pakietów klas – jeden pakiet przeznaczony na serwer drugi na klienta. 
Klient posiada interfejs graficzny zbudowany w bibliotece swing oraz klasę konfiguracyjną w której są ustawiane parametry połączeniowe. 
Serwer posiada klasę odpowiedzialną za kodowanie, parsowanie i obsługę wątków.
