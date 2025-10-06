---
title: 1.1 Wprowadzenie
layout: default
nav_order: 1           # Kolejność lekcji w obrębie Modułu 1
parent: Moduł 1
description: Odkryj moc P5.js i programowania kreatywnego.
---

## Wstęp
# Wprowadzenie: Po co programować, jeśli można tworzyć sztukę? 🎨

Przygotuj się na kurs, który odmieni Twoje spojrzenie na kody. Zapomnij o nudnych podręcznikach i skomplikowanych formułach! W naszym świecie, kod to pędzel, a p5.js to nasza cyfrowa paleta.

Wiem, co myślisz: "Programowanie? Ale ja nie umiem nawet zaprogramować budzika!" Spokojnie! Nasza misja jest prosta: zbudować most między logiką a kreatywnością. Nauczymy się, jak używać kodu, aby tworzyć ruchome obrazy, interaktywne instalacje i sztukę, która żyje i reaguje na świat.

Czy wiesz, że pętla for może być genialnym sposobem na narysowanie kosmicznej mgławicy, a zmienna mouseX zamieni się w wirtualny atrament? U nas programowanie to nie liczenie pieniędzy, tylko ożywianie wyobraźni!

***

## Co osiągniesz dzięki temu kursowi?

Po ukończeniu tego kursu będziesz potrafił:

* ✅ Zrozumieć podstawowe funkcje biblioteki **P5.js** (setup(), draw(), podstawowe kształty).
* ✅ Tworzyć **interaktywne grafiki** reagujące na ruch myszy i klawiatury.
* ✅ Wykorzystywać **losowość** i **pętle** do generowania złożonych, unikatowych wzorów.
* ✅ **Strukturyzować** projekt, używając funkcji i własnych klas (dla zaawansowanych projektów).

***

## Struktura Kursu (Spis Treści)

**Nawigacja jest najważniejsza!** Poniżej znajduje się dynamiczny spis treści, który ułatwi śledzenie postępów i szybkie przechodzenie do dowolnego modułu.

{% comment %}
    Ten kod jest powtórzeniem kodu z poprzedniej odpowiedzi, który automatycznie
    generuje hierarchię modułów i lekcji z pozostałych plików .md w repozytorium.
{% endcomment %}

{% assign sorted_pages = site.pages | sort: "nav_order" %}

{% assign modules = sorted_pages | where: "has_children", true %}

{% for module in modules %}
  <section class="module-summary">
    <h2><a href="{{ module.url | relative_url }}">{{ module.title }}</a></h2>
    
    <ol>
      {% assign lessons = sorted_pages | where: "parent", module.title %}
      
      {% for lesson in lessons %}
        <li><a href="{{ lesson.url | relative_url }}">{{ lesson.title }}</a></li>
      {% endfor %}
    </ol>
  </section>
{% endfor %}

***

## Zacznij tutaj: ➡️ **MODUŁ 1: Wprowadzenie i Płótno**

Kliknij na pierwszy moduł w menu bocznym lub powyżej, aby rozpocząć swoją przygodę z programowaniem kreatywnym! Powodzenia!