<!DOCTYPE html>
<html lang="pl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Twój Radykalny Plan 7-Dniowy: Redukcja 3 kg</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&display=swap');
        body { font-family: 'Inter', sans-serif; }
        .chart-container { position: relative; width: 100%; max-width: 800px; margin-left: auto; margin-right: auto; height: 350px; max-height: 400px; }
        .print-only { display: none; }
        @media print {
            body { background-color: white; color: black; }
            .no-print { display: none !important; }
            .print-only { display: block; }
            .chart-container { width: 100%; height: 300px; page-break-inside: avoid; }
            .print-section { page-break-after: always; }
            .shadow-lg, .shadow-md { box-shadow: none !important; }
            .bg-stone-50, .bg-white { background-color: white !important; }
        }
        .tab-active { border-bottom: 2px solid #0f766e; color: #0f766e; font-weight: 600; }
        .day-active { background-color: #0f766e; color: white; }
    </style>
</head>
<body class="bg-stone-100 text-stone-800 antialiased">

<div class="max-w-6xl mx-auto p-4 md:p-8">
    <div class="bg-white rounded-xl shadow-lg overflow-hidden border border-stone-200 print-section">
        <header class="bg-teal-800 text-white p-6 md:p-10 flex justify-between items-center">
            <div>
                <h1 class="text-3xl md:text-4xl font-bold mb-2">Cel: -3 kg w 7 Dni</h1>
                <p class="text-teal-100 text-lg">Raport i Plan Żywieniowy przygotowany dla Ciebie</p>
            </div>
            <button onclick="window.print()" class="no-print bg-teal-600 hover:bg-teal-500 text-white px-6 py-2 rounded-lg font-semibold transition-colors duration-200 flex items-center gap-2">
                <span class="text-xl">&#128438;</span> Drukuj Raport
            </button>
        </header>

        <div class="p-6 md:p-10 grid grid-cols-1 md:grid-cols-3 gap-8 border-b border-stone-200 bg-stone-50">
            <div class="md:col-span-2">
                <h2 class="text-2xl font-bold mb-4 text-teal-900">Twój Profil i Analiza</h2>
                <div class="grid grid-cols-2 sm:grid-cols-4 gap-4 mb-6 text-sm">
                    <div class="bg-white p-3 rounded shadow-sm border border-stone-100">
                        <span class="block text-stone-500">Wiek</span>
                        <span class="font-bold text-lg">57 lat</span>
                    </div>
                    <div class="bg-white p-3 rounded shadow-sm border border-stone-100">
                        <span class="block text-stone-500">Wzrost</span>
                        <span class="font-bold text-lg">170 cm</span>
                    </div>
                    <div class="bg-white p-3 rounded shadow-sm border border-stone-100">
                        <span class="block text-stone-500">Obecna waga</span>
                        <span class="font-bold text-lg">76 kg</span>
                    </div>
                    <div class="bg-white p-3 rounded shadow-sm border border-stone-100">
                        <span class="block text-stone-500">Cel</span>
                        <span class="font-bold text-lg text-teal-700">73 kg</span>
                    </div>
                </div>
                <p class="text-stone-600 leading-relaxed">
                    Jesteś aktywny fizycznie (rower), co jest świetną wiadomością. Twój obecny schemat – brak posiłków w ciągu dnia i obfite jedzenie wieczorem – przypomina niekontrolowany <strong>Intermittent Fasting (Post Przerywany)</strong>. Niestety, wieczorne łaknienie na węglowodany (makaron, chleb, słodycze, słodzona kawa) powoduje wyrzuty insuliny i odkładanie tkanki tłuszczowej oraz retencję wody. Wykorzystamy Twoją zdolność do niejedzenia rano i wprowadzimy metodę radykalną.
                </p>
            </div>
            <div class="bg-teal-50 p-6 rounded-lg border border-teal-100">
                <h3 class="font-bold text-teal-800 mb-2">Wybrana Metoda: PSMF + TRF</h3>
                <ul class="space-y-2 text-sm text-teal-900">
                    <li>&#10003; <strong>TRF (Time-Restricted Feeding):</strong> Okno żywieniowe 16:00 - 20:00. Tylko wtedy jesz.</li>
                    <li>&#10003; <strong>PSMF (Protein-Sparing Modified Fast):</strong> Dieta bardzo niskokaloryczna (~1000-1100 kcal), ultrawysokobiałkowa.</li>
                    <li>&#10003; <strong>Cel:</strong> Ochrona mięśni (na rower) przy maksymalnej redukcji glikogenu (wody) i tłuszczu.</li>
                    <li>&#10003; <strong>Zero cukru:</strong> Eliminacja węglowodanów odetnie wieczorne napady głodu po 2-3 dniach.</li>
                </ul>
            </div>
        </div>

        <nav class="flex border-b border-stone-200 no-print" id="main-nav">
            <button onclick="switchTab('overview')" id="tab-overview" class="px-6 py-4 text-stone-600 font-medium hover:text-teal-700 tab-active transition-colors">Wizualizacja Celu</button>
            <button onclick="switchTab('plan')" id="tab-plan" class="px-6 py-4 text-stone-600 font-medium hover:text-teal-700 transition-colors">Plan 7-Dniowy</button>
            <button onclick="switchTab('shopping')" id="tab-shopping" class="px-6 py-4 text-stone-600 font-medium hover:text-teal-700 transition-colors">Lista Zakupów</button>
            <button onclick="switchTab('rules')" id="tab-rules" class="px-6 py-4 text-stone-600 font-medium hover:text-teal-700 transition-colors">Zasady & Alkohol</button>
        </nav>

        <div id="content-overview" class="p-6 md:p-10 animate-fade-in print-section">
            <h2 class="text-2xl font-bold mb-4 text-stone-800">Przewidywana Utrata Masy Ciała</h2>
            <p class="text-stone-600 mb-6">W ciągu tych 7 dni stracisz około 1 kg czystej tkanki tłuszczowej. Pozostałe 2 kg to woda zmagazynowana z węglowodanami (glikogen). To normalny proces przy tak radykalnej zmianie żywienia i odcięciu cukrów.</p>
            <div class="chart-container">
                <canvas id="weightChart"></canvas>
            </div>
            <div class="mt-6 bg-yellow-50 border border-yellow-200 p-4 rounded-lg text-yellow-800 text-sm">
                <strong>Ostrzeżenie:</strong> Ten plan jest metodą szokową (VLCD - Very Low Calorie Diet). Zapewnia szybki wynik, ale może powodować spadek energii na rowerze w pierwszych 3 dniach (tzw. "keto flu"). Pij dużo wody i sol potrawy, aby zapobiec skurczom.
            </div>
        </div>

        <div id="content-plan" class="hidden animate-fade-in print-section">
            <div class="flex flex-col md:flex-row border-b border-stone-200 no-print">
                <div class="flex overflow-x-auto w-full md:w-auto" id="day-tabs">
                </div>
            </div>
            <div class="p-6 md:p-10 bg-stone-50">
                <div id="day-content" class="max-w-3xl mx-auto">
                </div>
            </div>
        </div>

        <div id="content-shopping" class="hidden p-6 md:p-10 animate-fade-in print-section">
            <h2 class="text-2xl font-bold mb-6 text-stone-800">Lista Zakupów na 7 Dni</h2>
            <p class="text-stone-600 mb-6 no-print">Kliknij element, aby go skreślić. Zrób zakupy w weekend, aby być gotowym.</p>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-8" id="shopping-lists">
            </div>
        </div>

        <div id="content-rules" class="hidden p-6 md:p-10 animate-fade-in print-section">
            <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
                <div>
                    <h2 class="text-2xl font-bold mb-4 text-stone-800">Nowe Standardy Żywienia</h2>
                    <ul class="space-y-4">
                        <li class="flex items-start">
                            <span class="text-teal-600 text-xl mr-3">&#9745;</span>
                            <div>
                                <strong class="block text-stone-800">Kawa i Herbata:</strong> 
                                Od dziś używasz słodzika (Erytrytol lub Stewia). Zero cukru, zero mleka przed godziną 16:00. Pij dużo, hamują apetyt.
                            </div>
                        </li>
                        <li class="flex items-start">
                            <span class="text-teal-600 text-xl mr-3">&#9745;</span>
                            <div>
                                <strong class="block text-stone-800">Pory posiłków:</strong> 
                                Nic nie jesz do 16:00. O 16:00 duży posiłek białkowy. O 19:30 kolacja (tzw. "oszukane" obżarstwo na warzywach). O 20:00 zamykasz okno.
                            </div>
                        </li>
                        <li class="flex items-start">
                            <span class="text-red-600 text-xl mr-3">&#9746;</span>
                            <div>
                                <strong class="block text-stone-800">Bezwzględny zakaz:</strong> 
                                Przez 7 dni zero makaronu, ryżu, pieczywa, słodyczy i owoców (poza garstką jagód w planie).
                            </div>
                        </li>
                    </ul>
                </div>
                
                <div class="bg-stone-800 text-stone-100 p-6 rounded-xl shadow-md">
                    <h2 class="text-2xl font-bold mb-4 text-teal-400">Alkohol i "Cheat"</h2>
                    <p class="mb-4">Zgodnie z życzeniem, uwzględniam najmniej inwazyjny alkohol dla Twojego celu.</p>
                    <div class="bg-stone-700 p-4 rounded-lg mb-4">
                        <strong class="block text-white text-lg mb-1">Dzień 6 (Sobota) - Wieczór</strong>
                        <p class="text-stone-300">Możesz wypić <strong>maksymalnie 2 kieliszki (300 ml) Wytrawnego Czerwonego Wina</strong> ALBO <strong>2 kieliszki (100 ml) czystej wódki/gynu z wodą gazowaną i cytryną</strong>.</p>
                    </div>
                    <p class="text-sm text-stone-400">Dlaczego? Te alkohole nie zawierają węglowodanów i nie podniosą drastycznie insuliny. Pamiętaj jednak, że podczas spalania alkoholu organizm wstrzymuje spalanie tłuszczu. Wypicie go obniży wynik końcowy o ok. 10-15%, ale uratuje psychikę.</p>
                </div>
            </div>

            <div class="mt-10 pt-6 border-t border-stone-200">
                <h3 class="text-lg font-bold text-stone-800 mb-2">Źródła naukowe i metodologiczne</h3>
                <p class="text-sm text-stone-500 mb-1">&#9672; <em>"The Protein-Sparing Modified Fast (PSMF)"</em> - badanie nad szybkimi metodami utraty wagi bez utraty mięśni (Bistrian BR et al., JAMA).</p>
                <p class="text-sm text-stone-500 mb-1">&#9672; <em>"Effects of Time-Restricted Eating on Weight Loss and Other Metabolic Parameters"</em> - analiza okien żywieniowych (Gabel K et al., Nutrition and Healthy Aging).</p>
                <p class="text-sm text-stone-500">&#9672; Rekomendacje diety ketogenicznej krótkoterminowej do redukcji wody i glikogenu (Volek & Phinney).</p>
            </div>
        </div>

    </div>
</div>

<script>
    const planData = {
        1: {
            title: "Poniedziałek: Szok Białkowy",
            meals: [
                { time: "Do 16:00", name: "Faza Postu", desc: "Czarna kawa (słodzik dozwolony), woda z solą kłodawską, czarna herbata.", kcal: "0" },
                { time: "16:00", name: "Posiłek 1 (Otwarcie Okna)", desc: "250g piersi z kurczaka z grilla, 300g brokułów na parze (skropionych 1 łyżką oliwy), pół awokado.", kcal: "550" },
                { time: "19:30", name: "Posiłek 2 (Kolacja)", desc: "Gigantyczna sałatka (zadowala potrzebę wieczornego obżarstwa): Duża miska miksu sałat, 1 puszka tuńczyka w wodzie (130g), 1 duży pomidor, ogórek, rzodkiewki, dressing z łyżki oliwy, cytryny i musztardy.", kcal: "400" }
            ],
            tip: "Pierwszy dzień bez węglowodanów. Wieczorem możesz czuć ból głowy. Wypij szklankę wody z płaską łyżeczką soli."
        },
        2: {
            title: "Wtorek: Adaptacja",
            meals: [
                { time: "Do 16:00", name: "Faza Postu", desc: "Kawa, herbata, woda.", kcal: "0" },
                { time: "16:00", name: "Posiłek 1", desc: "Omlet z 4 jaj (w tym 2 całe, 2 same białka) ze szpinakiem (garść) i 50g wędzonego łososia. Smażony na małej łyżeczce masła klarowanego.", kcal: "450" },
                { time: "19:30", name: "Posiłek 2", desc: "200g polędwiczki wieprzowej pieczonej, 250g kalafiora z piekarnika z papryką wędzoną, garść pomidorków koktajlowych.", kcal: "520" }
            ],
            tip: "Organizm wypłukuje wodę z glikogenem. Waga powinna pokazać już ok -1kg."
        },
        3: {
            title: "Środa: Przełamanie",
            meals: [
                { time: "Do 16:00", name: "Faza Postu", desc: "Kawa, herbata, woda.", kcal: "0" },
                { time: "16:00", name: "Posiłek 1", desc: "200g chudej wołowiny (np. ligawa, mielone) zasmażanej z cukinią (1 sztuka) i cebulą, przyprawy meksykańskie.", kcal: "500" },
                { time: "19:30", name: "Posiłek 2", desc: "Serek wiejski lekki (200g) z połową garści (15g) orzechów włoskich i małą garstką malin/borówek (50g) dla posmaku słodyczy.", kcal: "350" }
            ],
            tip: "Kryzys energetyczny minie jutro. Pij wodę gazowaną, rozpycha żołądek."
        },
        4: {
            title: "Czwartek: Rowerowy Spokój",
            meals: [
                { time: "Do 16:00", name: "Faza Postu", desc: "Kawa, herbata, woda.", kcal: "0" },
                { time: "16:00", name: "Posiłek 1", desc: "200g pieczonego dorsza lub innej białej ryby, 200g zielonej fasolki szparagowej, 1 łyżka masła na fasolkę.", kcal: "420" },
                { time: "19:30", name: "Posiłek 2", desc: "Duża porcja (250g) twarogu chudego zmiksowanego z rzodkiewką, szczypiorkiem i łyżką jogurtu greckiego. Podane na liściach cykorii.", kcal: "380" }
            ],
            tip: "Jeśli jedziesz na rower, zrób trening o niskiej intensywności (strefa 2). Organizm uczy się pobierać energię z tłuszczu."
        },
        5: {
            title: "Piątek: Stabilizacja",
            meals: [
                { time: "Do 16:00", name: "Faza Postu", desc: "Kawa, herbata, woda.", kcal: "0" },
                { time: "16:00", name: "Posiłek 1", desc: "Sałatka z 200g kurczaka, gotowanym jajkiem, porem i selerem naciowym. 1 łyżka majonezu wymieszana z jogurtem (sos).", kcal: "580" },
                { time: "19:30", name: "Posiłek 2", desc: "Zupa krem z cukinii i brokułów (bardzo gęsta, bez ziemniaków), posypana pestkami dyni (15g).", kcal: "300" }
            ],
            tip: "Głód wieczorny powinien być znacznie mniejszy. Jesteś na dobrej drodze."
        },
        6: {
            title: "Sobota: Dzień Nagrody (Alkohol)",
            meals: [
                { time: "Do 16:00", name: "Faza Postu", desc: "Kawa, herbata, woda.", kcal: "0" },
                { time: "16:00", name: "Posiłek 1", desc: "Stek wołowy chudy (250g), garść rukoli z pomidorkami, oliwa (10g).", kcal: "600" },
                { time: "19:30", name: "Posiłek 2", desc: "Deska serów i wędlin chudych: 50g camembert, 50g szynki parmeńskiej, oliwki (10 szt). ALKOHOL: 2 kieliszki wina wytrawnego LUB wódka z wodą wg Zasad.", kcal: "450 + Alk" }
            ],
            tip: "Ciesz się wieczorem. Pamiętaj, aby po alkoholu wypić 2 szklanki wody przed snem."
        },
        7: {
            title: "Niedziela: Ostatnia Prosta",
            meals: [
                { time: "Do 16:00", name: "Faza Postu", desc: "Kawa, herbata, woda.", kcal: "0" },
                { time: "16:00", name: "Posiłek 1", desc: "Ugotowane na twardo 3 jaja, 200g szparagów pieczonych, 1 plaster boczku pokruszony dla smaku.", kcal: "450" },
                { time: "19:30", name: "Posiłek 2", desc: "200g grillowanego fileta z indyka w ziołach, sałata masłowa z sosem winegret (oliwa+ocet).", kcal: "420" }
            ],
            tip: "Jutro rano stajesz na wagę. Pamiętaj, zważ się po toalecie, na czczo."
        }
    };

    const shoppingData = {
        "Mięso i Ryby": [
            "Pierś z kurczaka (ok. 500g)",
            "Polędwiczka wieprzowa (200g)",
            "Mielone wołowe chude (200g)",
            "Dorsz lub ryba biała (200g)",
            "Stek wołowy (250g)",
            "Filet z indyka (200g)",
            "Tuńczyk w puszce w wodzie (1 szt)",
            "Łosoś wędzony (50g)",
            "Szynka parmeńska (50g)",
            "Boczek wędzony (mały kawałek)"
        ],
        "Warzywa i Owoce": [
            "Brokuły (2 szt)",
            "Kalafior (1 duży)",
            "Cukinia (2 szt)",
            "Awokado (1 szt)",
            "Miks sałat (2 duże opakowania)",
            "Pomidory (3-4 szt) i pomidorki koktajlowe",
            "Ogórek (2 szt), rzodkiewki (pęczek)",
            "Szpinak świeży (opakowanie)",
            "Fasolka szparagowa zielona (200g)",
            "Szparagi (pęczek)",
            "Cebula, por, seler naciowy",
            "Rukola, sałata masłowa",
            "Cytryna (2 szt)",
            "Maliny lub borówki (100g)"
        ],
        "Nabiał i Jaja": [
            "Jajka (15 szt)",
            "Serek wiejski lekki (200g)",
            "Twaróg chudy (250g)",
            "Jogurt grecki (mały)",
            "Ser camembert (1 mały)",
            "Masło klarowane (małe)"
        ],
        "Inne (Spiżarnia)": [
            "Oliwa z oliwek",
            "Słodzik (Erytrytol / Stewia)",
            "Kawa, czarna herbata",
            "Sól kłodawska lub himalajska",
            "Orzechy włoskie (mała paczka)",
            "Pestki dyni",
            "Oliwki",
            "Musztarda",
            "Wino czerwone wytrawne (lub wódka na dzień 6)"
        ]
    };

    let weightChartInstance = null;

    function renderDayTabs() {
        const tabsContainer = document.getElementById('day-tabs');
        tabsContainer.innerHTML = '';
        for (let i = 1; i <= 7; i++) {
            const btn = document.createElement('button');
            btn.className = `px-4 md:px-6 py-3 font-semibold text-sm md:text-base border-r border-stone-200 transition-colors flex-shrink-0 ${i === 1 ? 'day-active' : 'bg-white text-stone-600 hover:bg-teal-50'}`;
            btn.innerText = `Dzień ${i}`;
            btn.onclick = () => showDay(i, btn);
            tabsContainer.appendChild(btn);
        }
    }

    function showDay(dayNum, btnElement) {
        document.querySelectorAll('#day-tabs button').forEach(b => {
            b.classList.remove('day-active');
            b.classList.add('bg-white', 'text-stone-600');
        });
        if(btnElement) {
            btnElement.classList.add('day-active');
            btnElement.classList.remove('bg-white', 'text-stone-600');
        }

        const data = planData[dayNum];
        let html = `<h3 class="text-2xl font-bold text-teal-900 mb-6">${data.title}</h3>`;
        
        data.meals.forEach((meal, idx) => {
            html += `
                <div class="bg-white p-6 rounded-xl shadow-sm border-l-4 border-teal-600 mb-4 transform transition hover:-translate-y-1">
                    <div class="flex flex-col md:flex-row md:items-center justify-between mb-2">
                        <span class="text-teal-700 font-bold text-lg">&#9200; ${meal.time} - ${meal.name}</span>
                        <span class="text-xs font-bold bg-stone-100 text-stone-500 px-3 py-1 rounded-full mt-2 md:mt-0">~${meal.kcal} kcal</span>
                    </div>
                    <p class="text-stone-700 text-lg">${meal.desc}</p>
                </div>
            `;
        });

        html += `
            <div class="mt-8 bg-teal-50 border border-teal-200 p-4 rounded-lg flex items-start">
                <span class="text-2xl mr-3 text-teal-600">&#10162;</span>
                <div>
                    <strong class="block text-teal-800">Wskazówka na dziś:</strong>
                    <span class="text-teal-900">${data.tip}</span>
                </div>
            </div>
        `;
        document.getElementById('day-content').innerHTML = html;
    }

    function renderShopping() {
        const container = document.getElementById('shopping-lists');
        container.innerHTML = '';
        for (const [category, items] of Object.entries(shoppingData)) {
            let html = `
                <div class="bg-white p-6 rounded-xl shadow-sm border border-stone-100 print-section">
                    <h3 class="text-xl font-bold text-teal-800 mb-4 border-b border-stone-100 pb-2">${category}</h3>
                    <ul class="space-y-2">
            `;
            items.forEach(item => {
                html += `
                    <li class="flex items-center cursor-pointer text-stone-700 hover:text-teal-700 group" onclick="toggleItem(this)">
                        <div class="w-5 h-5 border-2 border-stone-300 rounded mr-3 group-hover:border-teal-500 flex items-center justify-center text-white checkmark"></div>
                        <span class="select-none text-lg transition-all">${item}</span>
                    </li>
                `;
            });
            html += `</ul></div>`;
            container.innerHTML += html;
        }
    }

    function toggleItem(el) {
        const check = el.querySelector('.checkmark');
        const text = el.querySelector('span');
        if (text.classList.contains('line-through')) {
            text.classList.remove('line-through', 'text-stone-400');
            check.classList.remove('bg-teal-500', 'border-teal-500');
            check.innerHTML = '';
        } else {
            text.classList.add('line-through', 'text-stone-400');
            check.classList.add('bg-teal-500', 'border-teal-500');
            check.innerHTML = '&#10003;';
        }
    }

    function initChart() {
        const ctx = document.getElementById('weightChart').getContext('2d');
        if (weightChartInstance) {
            weightChartInstance.destroy();
        }
        
        weightChartInstance = new Chart(ctx, {
            type: 'line',
            data: {
                labels: ['Start', 'Dzień 1', 'Dzień 2', 'Dzień 3', 'Dzień 4', 'Dzień 5', 'Dzień 6', 'Dzień 7'],
                datasets: [
                    {
                        label: 'Glikogen i Woda (Szybki spadek)',
                        data: [76, 75.2, 74.5, 74.0, 73.8, 73.7, 73.6, 73.5],
                        borderColor: '#94a3b8',
                        backgroundColor: 'rgba(148, 163, 184, 0.2)',
                        fill: true,
                        tension: 0.3
                    },
                    {
                        label: 'Przewidywana Masa Całkowita (Cel: 73 kg)',
                        data: [76, 75.3, 74.7, 74.2, 73.8, 73.4, 73.1, 72.8],
                        borderColor: '#0f766e',
                        backgroundColor: '#0f766e',
                        borderWidth: 3,
                        pointRadius: 5,
                        pointBackgroundColor: '#ffffff',
                        fill: false,
                        tension: 0.3
                    }
                ]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false,
                scales: {
                    y: {
                        min: 72,
                        max: 76.5,
                        title: { display: true, text: 'Waga (kg)' }
                    }
                },
                plugins: {
                    legend: { position: 'top' },
                    tooltip: {
                        callbacks: {
                            label: function(context) {
                                let label = context.dataset.label || '';
                                if (label) { label += ': '; }
                                if (context.parsed.y !== null) { label += context.parsed.y + ' kg'; }
                                return label;
                            }
                        }
                    }
                }
            }
        });
    }

    function switchTab(tabId) {
        ['overview', 'plan', 'shopping', 'rules'].forEach(id => {
            document.getElementById('content-' + id).classList.add('hidden');
            document.getElementById('tab-' + id).classList.remove('tab-active');
        });
        
        document.getElementById('content-' + tabId).classList.remove('hidden');
        document.getElementById('tab-' + tabId).classList.add('tab-active');

        if (tabId === 'overview' && !weightChartInstance) {
            initChart();
        }
    }

    document.addEventListener('DOMContentLoaded', () => {
        renderDayTabs();
        showDay(1, document.querySelector('#day-tabs button'));
        renderShopping();
        initChart();
    });
</script>

</body>
</html>
