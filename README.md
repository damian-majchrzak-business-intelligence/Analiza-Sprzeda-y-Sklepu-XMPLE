# Analiza-Sprzedaży-Sklepu-XMPLE

Projekt analityczny w Power BI pokazujący trendy sprzedażowe według produktów oraz krajów wraz z dokumentacją biznesową.

# 📊 E-Commerce Sales Performance Dashboard (X-MPLE)

## Cel i Użytkownicy

* **Cel biznesowy:** Monitorowanie efektywności sprzedaży e-commerce, identyfikacja kluczowych trendów przychodowych oraz analiza preferencji zakupowych klientów w podziale na kraje.
* **Docelowy użytkownik:** Specjalista ds. sprzedaży (Sales Representative) potrzebujący danych wspierających codzienne decyzje operacyjne.

## Proces Biznesowy

Proces logistyczno-sprzedażowy obejmuje ścieżkę od złożenia zamówienia w sklepie internetowym, przez weryfikację płatności i kompletację towaru w magazynie, aż po wysyłkę do klienta końcowego. Dane z poszczególnych etapów są agregowane w celu optymalizacji stanów magazynowych oraz wsparcia strategii marketingowej.

## Kluczowe Wskaźniki Efektywności (KPI)

* **Total Revenue (Łączny przychód):** Sumaryczna wartość sprzedaży zrealizowanych zamówień.
  * *Logika obliczeń:* Suma(Cena_jednostkowa × Ilość) dla wszystkich transakcji o statusie "Zrealizowane".
* **Total Orders (Liczba zamówień):** Całkowita liczba unikalnych transakcji w systemie.
  * *Logika obliczeń:* Liczba_unikalnych(Numer_faktury).
* **Average Order Value (Średnia wartość zamówienia - AOV):** Średni przychód generowany przez pojedynczą transakcję.
  * *Logika obliczeń:* Łączny_przychód / Liczba_zamówień.

## Źródła Danych i Architektura

* **Źródło:** Plik Excel zawierający zestaw danych transakcyjnych e-commerce.

## Strategia Rozwoju i Kierunki Optymalizacji

* **Jakość danych:** Wdrożenie procesów oczyszczania danych na etapie ETL (np. obsługa duplikatów i formatów dat) w celu zwiększenia wiarygodności wskaźników.
* **Rozszerzenie zakresu analitycznego:** Wprowadzenie danych o kosztach logistycznych w celu obliczania marży netto (Profit Margin).
* **Automatyzacja (Data Pipeline):** Konfiguracja automatycznego odświeżania danych (Power BI Gateway) z lokalnego serwera w celu przejścia na tryb czasu rzeczywistego.
* **Analityka zaawansowana:** Wdrożenie prognozowania popytu (analiza predykcyjna trendów sprzedaży) oraz segmentacji klientów metodą RFM (Recency, Frequency, Monetary).gmentacji klientów metodą RFM (Recency, Frequency, Monetary).

