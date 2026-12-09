# OSM-to-CARLA-UE5-Editor-Russia

Консольная программа для Windows, которая из локального файла OpenStreetMap `.osm` создаёт карту для **CARLA Unreal Editor 5.8**. По умолчанию использует профиль дорог **РФ `ru_dense`**.

Программа запускает **TwinModel из CARLA Digital Twins** и его сценарий импорта Unreal. В репозитории есть патч TwinModel с профилем РФ и исправлениями геометрии. [CARLA Digital Twins](https://github.com/carla-simulator/carla-digitaltwins/tree/ue58-twins)

## Примеры:
- Сгенерированная карта 1
![Carla_1.png](images/Carla_1.png)
- Карта 2ГИС
![2gis_1.png](images/2gis_1.png)
- Сгенерированная карта 2
![Carla_2.png](images/Carla_2.png)
- Карта 2ГИС
![2gis_2.png](images/2gis_2.png)
- Сгенерированная карта 3
![Carla_3.png](images/Carla_3.png)
- Карта 2ГИС
![2gis_3.png](images/2gis_3.png)



## Требования

- Windows, Python **3.11 x64**, собранные CARLA `ue58-dev` и совместимый форк Unreal Engine **5.8** с редактором и командлетами.
- Python API CARLA для этой сборки и Python 3.11. Если API распакован в отдельную папку с модулем `carla`, передайте путь через `CARLA_PYTHON_DIR`.
- TwinModel на ревизии `0f21498813b8a1cb0ef81bc0bc93a171fc0c38a0` с [патчем](patches/twinmodel-ru-windows.patch). Для уже настроенной локальной копии повторная установка патча не требуется.

## Подготовка TwinModel с нуля

Выполните из корня этого репозитория в PowerShell.

```powershell
$twins = Join-Path $PWD.Path 'vendor\carla-digitaltwins'
$patch = Join-Path $PWD.Path 'patches\twinmodel-ru-windows.patch'
git -c core.autocrlf=false clone --branch ue58-twins https://github.com/carla-simulator/carla-digitaltwins.git $twins
git -C $twins checkout --detach 0f21498813b8a1cb0ef81bc0bc93a171fc0c38a0
git -C $twins apply --check $patch
git -C $twins apply $patch
py -3.11 -m pip install -e "$twins\TwinModel"
```

Если API CARLA уже установлен в Python 3.11, выбирается установленный модуль. Для локальной установки можно указать, например, `$env:CARLA_PYTHON_DIR = 'Z:\LENCA\PythonDeps\carla311'`. Переменные `TWINMODEL_DIR` и `CARLA_WORKSPACE` задают предлагаемые пути к TwinModel и папке с CARLA и Unreal.

## Запуск

```powershell
py -3.11 -X utf8 .\osm_to_carla.py
```

1. Укажите исходный `.osm`, папку TwinModel, корень Unreal Engine и папку с `CarlaUnreal.uproject`. **Enter** принимает предложенный путь.
2. Выберите папку результатов, уникальное имя уровня и профиль. Для территории РФ оставьте `ru_dense`.
3. Выберите, скачивать ли высоты. OSM читается локально, запросы к Overpass для этого процесса не нужны. Высоты по умолчанию загружаются из Copernicus, при выборе «нет» рельеф будет плоским.
4. После сохранения уровня скопируйте из консоли команду запуска редактора или запустите `open-editor.ps1` из папки результатов.

В папке результатов также остаются `.twin`, `.xodr`, меши, отчёт импорта и журналы. Уровень появляется в Content Browser под `/Game/Carla/Maps/Twins/<имя>/<имя>`. Видимые объекты зависят от тегов OSM и доступных ассетов CARLA. Светофоры в редакторе размещаются как визуальные объекты предварительного просмотра.

## Документация

- [Что изменено в TwinModel, CARLA и Unreal Engine](docs/CHANGES.md)
- [Лицензия CARLA Digital Twins для частей патча](patches/LICENSE-CARLA-Digital-Twins.txt)
