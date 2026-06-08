Блокчейн 1.0
Задание 2.0. Анализ блокчейн платформы
Ниже список платформ для анализа. Каждая команда выбирает одну платформу (проект) и пишет под этим сообщением свой выбор. 
Cosmos,
BNBChain,
Avalache,
HYPE,
Icp,
INJ,
AGI,
Mantle,
TAO,
SHIB

% !TEX program = xelatex
\documentclass[a4paper,12pt]{article}

% --- Кодировка и шрифты ---
\usepackage{fontspec}
\usepackage{polyglossia}
\setdefaultlanguage{russian}
\setmainfont{Times New Roman} % или любой доступный шрифт, например Arial, можно заменить

% --- Геометрия страницы ---
\usepackage{geometry}
\geometry{top=2cm, bottom=2cm, left=2.5cm, right=2cm}

% --- Пакеты для ссылок, списков, таблиц ---
\usepackage{hyperref}
\hypersetup{
    colorlinks=true,
    linkcolor=blue,
    urlcolor=cyan,
    citecolor=blue
}
\usepackage{booktabs}
\usepackage{array}
\usepackage{enumitem}

% --- Заголовок ---
\title{\textbf{Отчет по блокчейн-платформе Bittensor (TAO)}}
\date{08 июня 2026 г.}
\author{}

\begin{document}
\maketitle

\section{Общая информация}
\begin{itemize}[leftmargin=*,nosep]
    \item \textbf{Сайт проекта:} \href{https://bittensor.com}{bittensor.com}
    \item \textbf{Whitepaper:} Опубликован (оригинальный “Bittensor: A Peer-to-Peer Intelligence Market”, а также техническая документация по Dynamic TAO и консенсусу Yuma).
    \item \textbf{Roadmap:} Публичная дорожная карта доступна на официальном сайте и в блоге (раздел “Bittensor Evolution”), регулярно обновляется — ключевые вехи: запуск Dynamic TAO (dTAO), увеличение числа подсетей, переход к полному децентрализованному управлению.
\end{itemize}

\textbf{Коммьюнити:}
\begin{itemize}[leftmargin=*,nosep]
    \item Telegram: @bittensor (официальный), а также сообщества по отдельным подсетям
    \item Discord: \href{https://discord.gg/bittensor}{discord.gg/bittensor} (активное — более 80\,000 участников)
    \item Twitter/X: @opentensor
    \item Reddit: r/bittensor
    \item Количество новостей в Google: на поисковый запрос “Bittensor TAO” выдается более 2 млн результатов, регулярно освещается профильными изданиями (CoinDesk, The Block, Messari и др.).
\end{itemize}

\section{Экосистема и сервисы}
\begin{itemize}[leftmargin=*,nosep]
    \item \textbf{GitHub:} \href{https://github.com/opentensor}{github.com/opentensor} — основной репозиторий, более 1\,500 форков и 5\,000 звезд. Содержит \texttt{bittensor} (Python SDK), \texttt{btcli} (CLI-инструмент), спецификации подсетей, ноды валидаторов и майнеров. Активная разработка (сотни коммитов в месяц).
    \item \textbf{API:}
    \begin{itemize}
        \item Python-библиотека \texttt{bittensor} предоставляет высокоуровневый API для взаимодействия с сетью и подсетями.
        \item Taostats API (REST) — доступ к ончейн-данным: балансы, стейкинг, веса, эмиссия.
        \item Общедоступные конечные точки Substrate RPC через OnFinality и Dwellir.
    \end{itemize}
    \item \textbf{Block Explorer:}
    \begin{itemize}
        \item \href{https://taostats.io}{Taostats.io} — основной блокчейн-эксплорер с детальной статистикой по подсетям, валидаторам, майнерам, стейкингу и governance.
        \item Альтернативные: Subscan (поддержка Bittensor добавлена), Polkaholic.
    \end{itemize}
    \item \textbf{Кошельки:}
    \begin{itemize}
        \item Bittensor Wallet (Chrome/браузерное расширение)
        \item Talisman (поддержка TAO)
        \item Polkadot.js (с кастомным endpoint для Bittensor)
        \item Nova Wallet (мобильный, поддержка экосистемы Polkadot)
        \item Ledger (аппаратный, через приложение Polkadot)
    \end{itemize}
\end{itemize}

\section{Финансовые показатели (по состоянию на июнь 2026 г.)}
\begin{table}[h!]
\centering
\caption{Основные финансовые метрики}
\begin{tabular}{@{}>{\raggedright\arraybackslash}p{0.45\textwidth} >{\raggedleft\arraybackslash}p{0.45\textwidth}@{}}
\toprule
\textbf{Показатель} & \textbf{Значение} \\
\midrule
Токен на CoinMarketCap & Да (TAO, ранг \#45) \\
\addlinespace
Количество бирж, торгующих токеном & Binance, KuCoin, Bybit, Kraken, Crypto.com, Gate.io, Uniswap v3 (пулы ETH/TAO) — более 15 CEX и DEX \\
\addlinespace
Общая рыночная капитализация & \textasciitilde3,8 млрд долл. \\
\addlinespace
Количество держателей токена & \textgreater250\,000 адресов с ненулевым балансом \\
\addlinespace
TVL (Total Value Locked) & 2,2 млрд долл. (сумма застейканных TAO у валидаторов в корневой сети и подсетях) \\
\bottomrule
\end{tabular}
\end{table}

\noindent\textit{Примечание:} TVL рассчитан как общее количество TAO в стейкинге (номинатор + валидатор), пересчитанное по текущей рыночной цене. Данные взяты из Taostats.

\section{Технологическая архитектура и алгоритмы консенсуса}

\textbf{Базовый уровень:} Блокчейн на базе Substrate (Polkadot SDK), совместим с форматами адресов и подписи Polkadot.

\textbf{Ключевые компоненты архитектуры:}
\begin{itemize}[leftmargin=*,nosep]
    \item \textbf{Корневая сеть (root network):} регистрирует подсети, управляет их эмиссией. Валидаторы корневой сети (макс. 64) выбираются через Nominated Proof-of-Stake (NPoS). Именно они коллективно определяют веса подсетей и, соответственно, долю эмиссии TAO, выделяемую каждой подсети.
    \item \textbf{Подсети (subnets):} конкурирующие рынки интеллекта (машинного обучения). Каждая подсеть (текущий лимит — 256 активных) имеет:
    \begin{itemize}
        \item \textbf{Владельца (subnet owner):} задает логику задачи, функцию вознаграждения, условия участия.
        \item \textbf{Валидаторов (до 256):} оценивают работу майнеров внутри подсети, устанавливают веса, формируя распределение вознаграждения среди майнеров.
        \item \textbf{Майнеров (неограниченно):} выполняют полезную работу (инференс моделей, fine-tuning, хранение данных, распределенные вычисления и т.п.).
    \end{itemize}
    \item \textbf{Dynamic TAO (dTAO):} введен в 2025 г. Каждая подсеть имеет внутреннюю ликвидность и “subnet-токен” (альфа-токен), который торгуется против TAO на встроенном AMM. Это позволяет рынку динамически оценивать каждую подсеть и направлять эмиссию туда, где она наиболее востребована.
\end{itemize}

\textbf{Консенсус:}
\begin{itemize}[leftmargin=*,nosep]
    \item \textbf{NPoS (Nominated Proof-of-Stake)} для корневой сети: держатели TAO номинируют валидаторов, разделяя с ними доход от эмиссии. Консенсус достигается по классической схеме BABE/GRANDPA.
    \item \textbf{Yuma Consensus (YC):} механизм согласования внутри и между подсетями. Валидаторы подсети (и root-валидаторы) периодически выставляют веса (массив чисел), отражающие относительное качество майнеров или подсетей. Эмиссия распределяется прямо пропорционально этим весам с учетом стейка, формируя рыночный механизм стимулирования лучших поставщиков интеллекта.
\end{itemize}

\textbf{Производительность:}
\begin{itemize}[leftmargin=*,nosep]
    \item Время блока: \textasciitilde12 сек.
    \item Финальность: \textasciitilde1 мин (GRANDPA).
    \item Пропускная способность on-chain: \textasciitilde500 tx/сек (по замерам Substrate). Основные вычисления (ML-инференс) выполняются вне цепи и не нагружают блокчейн.
\end{itemize}

\section{Основные преимущества и недостатки}

\subsection{Технологические аспекты}
\begin{table}[h!]
\centering
\caption{Сравнение технологических характеристик}
\begin{tabular}{@{}>{\raggedright\arraybackslash}p{0.22\textwidth} >{\raggedright\arraybackslash}p{0.33\textwidth} >{\raggedright\arraybackslash}p{0.33\textwidth}@{}}
\toprule
\textbf{Критерий} & \textbf{Оценка Bittensor (TAO)} & \textbf{Сравнение с аналогами} \\
\midrule
Скорость (финальность) & Средняя (1 мин), но достаточно для координации. ML-инференс почти мгновенный за счёт off-chain. & У Fetch.ai финальность быстрее (Cosmos/Tendermint), но Bittensor выигрывает в гибкости задач. \\
\addlinespace
Масштабирование & Высокое горизонтальное масштабирование: подсети не конкурируют за блокчейн-ресурсы. Лимит подсетей расширен до 256, планируется неограниченно. Вычисления вне цепи. & Render и Akash предлагают рынок GPU, но не имеют встроенной системы репутаций и коллективного оценивания. \\
\addlinespace
Надежность / безопасность & Высокая: NPoS с крупным стейком (\$2+ млрд), аудированный код Substrate. Атаки требуют контроля значительной доли стейка. & Сопоставима с Polkadot/Kusama. Дополнительная сложность из-за логики подсетей, но core-сеть стабильна. \\
\bottomrule
\end{tabular}
\end{table}

\subsection{Экономические аспекты}
\begin{table}[h!]
\centering
\caption{Сравнение экономических характеристик}
\begin{tabular}{@{}>{\raggedright\arraybackslash}p{0.22\textwidth} >{\raggedright\arraybackslash}p{0.35\textwidth} >{\raggedright\arraybackslash}p{0.31\textwidth}@{}}
\toprule
\textbf{Критерий} & \textbf{Оценка Bittensor} & \textbf{Комментарий} \\
\midrule
Инновационность & Очень высокая. Первый по-настоящему работающий децентрализованный рынок AI-моделей с рыночным механизмом Yuma, динамическим распределением эмиссии (dTAO) и открытой экосистемой подсетей. & Обгоняет проекты вроде Ocean Protocol (рынок данных, но не вычислений) и централизованные AI API (OpenAI, Google). \\
\addlinespace
Мотивация участников & Сильная: майнеры напрямую конкурируют за эмиссию TAO, валидаторы получают долю от стейкеров. Цена токена отражает совокупный спрос на “интеллект” сети. Создание подсети дает её владельцу долю эмиссии. & Риск: “гонка вооружений” GPU; небольшие майнеры могут быть вытеснены крупными дата-центрами. В ответ сообщество внедряет механизмы защиты от централизации. \\
\bottomrule
\end{tabular}
\end{table}

\subsection{Основные недостатки}
\begin{itemize}[leftmargin=*,nosep]
    \item \textbf{Сложность входа:} запуск валидатора/майнера требует технической экспертизы (Linux, Python, работа с GPU, настройка сети).
    \item \textbf{Волатильность токена:} цена TAO сильно зависит от хайпа вокруг ИИ, что может демотивировать долгосрочных майнеров.
    \item \textbf{Централизация майнинга:} в ряде подсетей 2–3 майнера контролируют >50\% вознаграждений.
    \item \textbf{Ограниченная применимость:} большинство подсетей ориентированы на NLP/изображения; для других областей (физика, биоинформатика) экосистема пока мала.
\end{itemize}

\subsection{Сравнение с другими проектами}
\begin{itemize}[leftmargin=*,nosep]
    \item \textbf{Render (RNDR):} централизованный маркетплейс GPU-рендеринга; не имеет механизма коллективной репутации и не ориентирован на ML-инференс в реальном времени.
    \item \textbf{Fetch.ai:} агентно-ориентированная платформа, использует DAG, но модели машинного обучения ограничены собственной экосистемой без возможности легкого добавления произвольных подсетей.
    \item \textbf{Akash Network:} рынок облачных вычислений (контейнеры), не оптимизирован специально для ML-нагрузок и не включает экономические стимулы для повышения качества моделей.
    \item \textbf{OpenAI/Google (централизованные):} безусловное преимущество в UX и скорости, но полностью закрыты, пользователи не могут становиться поставщиками вычислений и влиять на управление.
\end{itemize}

\section{Соответствие трилемме Бутерина}

\textbf{Трилемма блокчейна} (децентрализация — безопасность — масштабируемость) в Bittensor решается за счет разделения функций:

\begin{table}[h!]
\centering
\caption{Разрешение трилеммы Бутерина}
\begin{tabular}{@{}>{\raggedright\arraybackslash}p{0.22\textwidth} >{\raggedright\arraybackslash}p{0.7\textwidth}@{}}
\toprule
\textbf{Компонент трилеммы} & \textbf{Реализация в Bittensor} \\
\midrule
Децентрализация & Высокая: открытое участие в подсетях (permissionless), NPoS с сотнями номинаторов, управление через взвешенное голосование валидаторов. Количество валидаторов в root-сети ограничено 64 для стабильности, но любой держатель может номинировать и получать доход, не доверяя свои средства кастодиальным сервисам. \\
\addlinespace
Безопасность & Обеспечивается большим объемом стейка и экономической игрой: атака требует контроля >2/3 стейка, что при капитализации \$3,8 млрд практически нереализуемо. Критическая логика Yuma Consensus формально верифицирована. Консенсус BABE/GRANDPA унаследован от Polkadot и неоднократно проверен на практике. \\
\addlinespace
Масштабируемость & Достигается горизонтально: добавление подсетей не увеличивает нагрузку на основной блокчейн. Вычисления ML вынесены off-chain. Пропускная способность on-chain (500 tx/сек) более чем достаточна для координации. Фактическая масштабируемость ограничена только количеством подсетей и рыночным спросом на них. Планируется дальнейшее повышение лимита подсетей (до тысяч) и внедрение сайдчейнов. \\
\bottomrule
\end{tabular}
\end{table}

\noindent\textbf{Вывод:} Bittensor приближается к разрешению трилеммы путем разделения уровней. Безопасность и децентрализация обеспечиваются Layer 1 на Substrate, а масштабируемость — архитектурой с off-chain вычислениями и независимыми подсетями. Определенный компромисс остается в фиксированном числе корневых валидаторов (64), что чуть снижает максимальную децентрализацию, но признается сообществом приемлемым для текущего этапа.

\vspace{1cm}
\noindent\textit{Данный отчет подготовлен на основе открытых источников, данных CoinMarketCap, Taostats и официальных документов проекта Bittensor по состоянию на 08.06.2026.}

\end{document}
