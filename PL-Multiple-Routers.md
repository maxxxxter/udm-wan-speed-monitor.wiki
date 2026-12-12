[Przegląd](PL-Overview) · [Instalacja](PL-Installation) · [Konfiguracja](PL-Setup) · [Funkcje](PL-Features) · [Kilka routerów](PL-Multiple-Routers) · [Home Assistant i Prometheus](PL-Integrations) · [Motywy](PL-Themes) · [Rozwiązywanie problemów](PL-Troubleshooting) · [Prywatność](PL-Privacy)

# Kilka routerów

Oprócz routera głównego możesz dodać **do 4 dodatkowych routerów**, na przykład dom i biuro w jednym oknie.
Łącza dodatkowych routerów pojawiają się jako osobne karty. Test prędkości i najwięksi odbiorcy dotyczą routera głównego.

## Dodawanie routera

*Ustawienia → Dodatkowe routery → Dodaj*: nazwa, adres i dane logowania (hasło lub klucz API), tak jak przy [routerze głównym](PL-Setup).

## Rola

| Rola | Działanie |
|---|---|
| **Równoległy** | działa normalnie obok, wszystkie łącza są wyświetlane |
| **Router zapasowy** | czeka w gotowości; aplikacja informuje, gdy przejmuje ruch i gdy wraca do gotowości |

Przełącznikiem **Wł./wył.** możesz tymczasowo wyłączyć router bez usuwania go.

## Stałe identyfikatory (od 2.0.2)

Każdy dodatkowy router dostaje stały identyfikator. Są do niego przypisane jego historia, nazwy jego łączy, taryfy i limity danych.
Gdy usuniesz router, pozostałe zachowują wszystko. Nowo dodany router nie dziedziczy niczego po usuniętym.
Łącza usuniętych routerów znikają ze statystyk i raportu tygodniowego.

## Nieaktualne wartości

Jeśli router przez jakiś czas nic nie zgłasza (co najmniej 30 sekund lub pięciokrotność interwału odpytywania), aplikacja pokazuje jego łącza
bez wartości pomiarowych i z nieznanym stanem. Stare liczby nigdy nie są podawane jako aktualne – również do MQTT ani Prometheusa.
