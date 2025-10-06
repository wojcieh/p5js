---
title: Spis treści
layout: default
nav_order: 0
has_children: true # KLUCZOWE: Mówi, że to jest węzeł nadrzędny
---
## Po co programować, jeśli można tworzyć sztukę?
Spis treści
0.  Start: Cyfrowa Paleta i rozgrzewka
    1. Wprowadzenie: Po co programować, jeśli można tworzyć sztukę?
    2. Zapoznanie ze środowiskiem p5.js Web Editor. setup() (scena) i draw() (klatki filmu)
1. Moduł I: Płótno i Ozdabianie
   1. System współrzędnych 2D (lewitowanie kształtów)
   2. Rysowanie podstawowych kształtów: rect(), ellipse(), line(), triangle() (budowanie z klocków)
   3. Stylizacja: fill(), stroke(), strokeWeight(), noStroke(), noFill() (kolor i faktura)
2. Moduł II: Skrzynki na Skarby (Pamiętanie)
   1. Wprowadzenie do zmiennych (let): Co to są i dlaczego to są nasze notatniki
   2. Zastosowanie zmiennych do kontroli pozycji i rozmiaru kształtów (dynamiczne proporcje)
   3. Wbudowane zmienne p5.js: width, height, frameCount (czas i przestrzeń)
3. Moduł III: Dotyk Myszki (Gadamy z Kodem)
   1. Interakcja 1: Pozycja kursora: mouseX, mouseY (tworzenie "śladu myszy")
   2. Interakcja 2: Zmienne pmouseX, pmouseY (rysowanie z prędkością/inercją
   3. Magiczna Transformacja: funkcja map() (przekładanie ruchu na kolor, dźwięk lub rozmiar)
   4. Projekt 1: Interaktywny Horyzont (zmiana tła, jakbyśmy patrzyli przez kalejdoskop)
4. Moduł IV: Magiczne 'Jeśli' (Podejmowanie Decyzji)
   1. Funkcje warunkowe: if i else. Operatory porównania (Czy to jest większe/mniejsze?)
   2. Operatory logiczne: && (i), || (lub). Tworzenie zasad dla naszego kodu.
   3. Projekt 2: Magiczny Przycisk Stanu (obiekt zmieniający się, gdy go "zauważymy")
5. Moduł V: Kopiowanie Wzorów (Wielkie Powtórzenia)
   1. Wprowadzenie do pętli for: struktura (liczymy od 0, aż do...)
   2. Praktyczne zastosowanie pętli: Rysowanie rzędu i kolumny obiektów
   3. Siatki fraktalne: Łączenie dwóch pętli for (pętla w pętli) do tworzenia siatek 2D
   4. Sztuczki z if w pętli: Tworzenie wzorów mozaiki i szachownicy
6. Moduł VI: Cała Banda (Zarządzanie Tłumem)
   1. Tablice (Arrays): Jak przechowywać dziesięć, sto, tysiąc cząsteczek jednocześnie?
   2. Funkcja random(): Wprowadzenie elementu kontrolowanego chaosu
   3. Projekt 3: Generowanie Gwiezdnego Pyłu (dynamiczny deszcz/śnieg/rój)
7. Moduł VII: Własne Supermoce (Przepisy na Kod)
   1. Własne funkcje: Deklaracja i wywoływanie (tworzenie skrótów do zadań)
   2. Wprowadzenie do obiektów: Pojęcie klasy (przepis) i instancji (ciastko)
   3. Definiowanie prostej klasy: Właściwości i metody (jak tworzyć "ożywione" klocki)
   4. Moduł VIII: Wirtualne Życie (Oddech dla Kodu)
   5. Projekt 4: Tworzenie klasy Particle (cząsteczka z własną osobowością)
   6. Projekt 4: Kontrola wielu obiektów: tworzenie roju
   7. Animacja obiektów: Zastosowanie klas i pętli do stworzenia symulacji cząsteczek/bąbelków
9. Moduł IX: Napisy i Wczytywanie Wizji
   1.  Typografia: textSize(), textAlign(), text() (jak rozmawiać na płótnie)
   2.  Wczytywanie obrazów i fontów (rozszerzanie możliwości wizualnych)
10. Wielki Finał Projektowy
    1.  Projekt końcowy: Pomysł i Planowanie Wizji (burza mózgów, szkice)
    2.  Projekt końcowy: Implementacja i animacja złożonych interakcji
    3.  Projekt końcowy: Estetyka i dopracowanie (Polishing, czyli szlifowanie diamentu)
    4.  Projekt końcowy: Obrona i Prezentacja (Pokaz Światu!)


---
title: Pełny Spis Treści Kursu P5.js
layout: default
nav_order: 1 # Opcjonalnie: ustawia tę stronę na początku nawigacji
---

# Pełny Spis Treści Kursu P5.js

{% comment %}
  Pętla grupuje wszystkie strony i sortuje je według parent (Moduł) oraz nav_order (Lekcja)
{% endcomment %}

{% assign sorted_pages = site.pages | sort: "nav_order" %}

{% assign modules = sorted_pages | where: "has_children", true %}

{% for module in modules %}
  <section class="module-summary">
    <h2><a href="{{ module.url | relative_url }}">{{ module.title }}</a></h2>

    <ol>
      {% comment %} Filtrujemy strony, których parentem jest bieżący moduł {% endcomment %}
      {% assign lessons = sorted_pages | where: "parent", module.title %}
      
      {% for lesson in lessons %}
        <li><a href="{{ lesson.url | relative_url }}">{{ lesson.title }}</a></li>
      {% endfor %}
    </ol>
  </section>
{% endfor %}
