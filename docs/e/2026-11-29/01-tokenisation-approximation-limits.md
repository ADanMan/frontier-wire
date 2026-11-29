---
date: 2026-11-29
rubric: ai
title_ru: Препринт уточняет пределы универсальных гарантий токенизации
title_en: Preprint sharpens limits on universal tokenisation guarantees
dek_ru: Условный результат для худших случаев не отменяет хороших практических токенизаторов на конкретных данных.
dek_en: A conditional worst-case result does not rule out good practical tokenisers on particular datasets.
source: http://arxiv.org/abs/2611.34938v1
generated: true
---

## Русская версия

Авторы препринта [Tokenisation is not in APX](http://arxiv.org/abs/2611.34938v1) исследуют теоретический предел выбора токенизатора. Первая версия работы опубликована 25 ноября и была доступна до утреннего слота 29 ноября. Главный результат сформулирован при условии P≠NP: для рассмотренных постановок нет полиномиального алгоритма, который на всех допустимых входах гарантирует приближение к оптимуму с любым фиксированным постоянным множителем. Это утверждение о гарантии в худшем случае, а не сообщение, что привычные токенизаторы перестали работать или плохо обрабатывают каждую реальную коллекцию текстов.

Токенизация разбивает исходные строки на последовательности элементов словаря. При выборе словаря можно оценивать разные цели, и авторы рассматривают две: число токенов для представления набора данных и отрицательное логарифмическое правдоподобие униграммной модели. Первая связана с компактностью представления, вторая — с выбранной вероятностной оценкой. Это конкретные математические критерии. Нельзя автоматически заменить их итоговым качеством языковой модели, удобством приложения или любым другим желаемым свойством: теоремы доказываются для определённых задач оптимизации, а не для всех возможных целей сразу.

Работа охватывает прямую и восходящую токенизацию. В первом случае выбирается словарь, а сегментация подбирается в его рамках; во втором используется последовательность слияний соседних токенов. Авторы относят UnigramLM к первому типу, BPE — ко второму. Основной отрицательный результат действует уже для алфавита из двух символов и распространяется на более крупные алфавиты. Отдельно для прямой токенизации над односимвольным алфавитом установлена APX-трудность. Это различающиеся утверждения; односимвольный случай нельзя без оговорки описывать тем же более сильным выводом, что и двоичный.

Доказательства используют специально построенные входы и сведения задач. Для прямой токенизации авторы исходят из задачи finite-word rank, а для восходящей — из максимального разреза на кубических графах. Смысл такой конструкции — показать, что обещанная универсальная гарантия позволила бы решать другую вычислительно трудную задачу. Редакция прочитала основной текст с определениями, формулировками, схемами доказательств и ограничениями, но не проводила независимой формальной проверки всех доказательств в приложениях. Результаты здесь атрибутированы авторам препринта, а не выдаются за собственную математическую верификацию.

В разделе ограничений прямо сказано, что построенные наборы существенно отличаются от естественных текстов. Поэтому результат мало говорит о конкретных корпусах, где действующие методы могут быть близки к оптимуму. Другие цели и варианты алгоритмов также не охвачены автоматически. Практическое продолжение, которое предлагают авторы, — искать гарантии для определённых данных. Наличие хорошего результата на таком наборе совместимо с отсутствием одной сильной гарантии на всех мыслимых входах: эти два вопроса не противоречат друг другу и требуют разных способов проверки.

### Почему это важно

Заголовок о невозможности легко принять за запрет на полезную инженерную работу. Здесь граница проходит точнее: универсальное обещание качества оптимизации отличается от измеренного качества на нужном корпусе. Работа помогает формулировать такие обещания аккуратно — с указанием цели, класса алгоритмов, данных и предположения, на котором основан теоретический вывод.

## English version

The preprint [Tokenisation is not in APX](http://arxiv.org/abs/2611.34938v1) investigates a theoretical limit on choosing tokenisers. Its first version appeared on November 25, before the November 29 morning slot. Assuming P≠NP, the authors rule out polynomial-time algorithms guaranteeing approximation within any fixed constant factor of the optimum on all allowed inputs for the studied formulations. This is a worst-case guarantee result, not a report that familiar tokenisers have stopped working or perform poorly on every real collection of text.

Tokenisation segments source strings into sequences drawn from a vocabulary. Different objectives can guide vocabulary selection. The paper studies two: the number of tokens representing a dataset and unigram negative log-likelihood. One concerns compactness; the other uses a particular probabilistic objective. These are specific mathematical criteria. They cannot automatically be replaced by a language model's downstream quality, application usability or any other desired property. Theorems about particular optimisation problems do not simultaneously settle every possible goal for a text-processing system.

The work covers direct and bottom-up tokenisation. Direct tokenisation chooses a vocabulary and segments within it; bottom-up tokenisation applies a sequence of adjacent-token merges. The authors identify UnigramLM with the first class and BPE with the second. The main negative result already applies to a two-symbol alphabet and extends to larger ones. A separate result establishes APX-hardness for direct tokenisation over a unary alphabet. These are different claims: the unary case should not be silently assigned the stronger statement established for binary tokenisation.

The proofs use constructed instances and reductions. For direct tokenisation the starting point is finite-word rank; for bottom-up tokenisation it is maximum cut on cubic graphs. The idea is to show that the proposed universal approximation guarantee would permit solving another computationally hard problem. We read the main text's definitions, theorem statements, proof sketches and limitations, but did not independently perform a formal audit of every appendix proof. The findings are attributed to the preprint's authors, rather than presented as our own mathematical verification.

The limitations section explicitly says the constructed datasets differ substantially from natural text. The results consequently say little about particular natural-language corpora, where existing methods may approach the optimum. Other objectives and algorithm variants are not automatically covered. The authors propose pursuing guarantees specific to datasets. A good outcome on one such collection can coexist with the absence of a single strong guarantee across every conceivable input. Those questions do not contradict each other and call for different kinds of evidence.

### Why it matters

An impossibility headline can sound like a prohibition on useful engineering. The boundary here is more precise: a universal optimisation promise differs from measured quality on a relevant corpus. The paper encourages clearer claims that identify the objective, algorithm class, data and complexity assumption underlying the conclusion, without turning a worst-case theorem into a verdict on every deployed tokeniser.
