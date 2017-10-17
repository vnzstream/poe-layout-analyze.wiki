## The Lower Prison алгоритм поиска выхода
<ol>
<li>идем до вейпоинта</li>
<li>уже на этом этапе справа может стать видно книжку (трайал) за картой, если да, лейаут найден - <b>[A] (выход снизу слева)</b></li>
<li>если нет, двигаемся направо. надо пройти только 2 комнаты строго направо для проверки (может быть 1 комната, например, сдвоенная или же направо всего одна комната, дальше путь вниз)</li>
<li>уже на этом этапе сверху над нами может появиться книжка (трайал) за картой, если да, лейаут найден - <b>[B] (выход снизу справа)</b></li>
<li>если нет, смотрим, есть ли путь вверх (от наших первых двух комнат, либо просвечивается через следующие)
<ol>
<li type="1">путь есть, идем по нему, если оказывается дед енд (обычно понятно супер быстро по первой же комнате), то это лейаут <b>[F] (выход снизу по-центру, по пути справа)</b>, просто уходим назад вниз и еще ниже к выходу</li>
<li type="1">путь есть, идем по нему, не видим дед енда, лейаут найден, это лейаут <b>[C] (выход сверху справа)</b></li>
<ol>
</li>
<li>пути нет, запоминаем, куда был путь (направо, вниз или и то, и другое) и возвращаемся к вейпоинту, идем налево</li>
<li>если справа был путь вниз (только вниз, не оба пути вниз и направо), мы вернулись налево и путь тоже вниз, лейаут найден - <b>[D] (выход снизу по-центру, по пути слева)</b></li>
<li>если справа был путь дальше направо (только направо), мы вернулись налево и там есть путь наверх (в первых двух комнатах), либо его видно в след комнатах, лейаут найден - <b>[E] (выход сверху слева)</b></li>
<li>если справа был путь дальше направо (либо оба пути вниз и направо), мы вернулись налево и путь вниз (либо дед-енд в первой же комнате), то лейаут найден - <b>[C] (выход сверху справа)</b>, возвращаемся направо</li>
<li>если справа был путь дальше вниз (либо оба вниз и направо), мы вернулись налево и видим путь дальше налево, либо наверх, лейаут найден - <b>[F] (выход снизу по-центру, по пути справа)</b>, возвращаемся направо от вейпоинта и идем вниз</li>
<li>остается последний супер-редкий лейаут <b>[G] (выход снизу по-центру, по пути как слева, так и справа)</b>, скорее всего, если следовали алгоритму, то уже нашли его, этот пункт здесь просто чтобы вы знали о его существовании</li>
</ol>

## The Lower Prison лейауты

Кликабельно. Если картинки плохо видно, можно открыть в новой вкладке и приблизить.

Лейауты отсортированы в порядке от лучших к худшим.

<details>
<summary>Лейаут [A]</summary>
[[https://raw.githubusercontent.com/vnzstream/poe-layout-analyze/master/lower-prison/A/1p.jpg]]
[[https://raw.githubusercontent.com/vnzstream/poe-layout-analyze/master/lower-prison/A/2p.jpg]]
</details>
<details>
<summary>Лейаут [B]</summary>
[[https://raw.githubusercontent.com/vnzstream/poe-layout-analyze/master/lower-prison/B/1p.jpg]]
[[https://raw.githubusercontent.com/vnzstream/poe-layout-analyze/master/lower-prison/B/2p.jpg]]
</details>
<details>
<summary>Лейаут [C]</summary>
[[https://raw.githubusercontent.com/vnzstream/poe-layout-analyze/master/lower-prison/C/1p.jpg]]
[[https://raw.githubusercontent.com/vnzstream/poe-layout-analyze/master/lower-prison/C/2p.jpg]]
</details>
<details>
<summary>Лейаут [D]</summary>
[[https://raw.githubusercontent.com/vnzstream/poe-layout-analyze/master/lower-prison/D/1p.jpg]]
[[https://raw.githubusercontent.com/vnzstream/poe-layout-analyze/master/lower-prison/D/2p.jpg]]
</details>
<details>
<summary>Лейаут [E]</summary>
[[https://raw.githubusercontent.com/vnzstream/poe-layout-analyze/master/lower-prison/E/1p.jpg]]
</details>
<details>
<summary>Лейаут [F]</summary>
[[https://raw.githubusercontent.com/vnzstream/poe-layout-analyze/master/lower-prison/F/1p.jpg]]
[[https://raw.githubusercontent.com/vnzstream/poe-layout-analyze/master/lower-prison/F/2p.jpg]]
</details>
<details>
<summary>Лейаут [G]</summary>
[[https://raw.githubusercontent.com/vnzstream/poe-layout-analyze/master/lower-prison/G/1p.jpg]]
[[https://raw.githubusercontent.com/vnzstream/poe-layout-analyze/master/lower-prison/G/2p.jpg]]
</details>