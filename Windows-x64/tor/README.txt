Tor Expert Bundle 16.0.4 (Tor 0.4.9.18)
=======================================

Это официальный Tor Expert Bundle с сайта Tor Project:
https://www.torproject.org/download/tor/
https://dist.torproject.org/torbrowser/16.0.4/

Комплект включает tor, geoip/geoip6, плагины PT (lyrebird, conjure-client)
и лицензии в каталоге docs/.

Obhod запускает tor дочерним процессом, передаёт ему сгенерированный torrc
и использует SOCKS 127.0.0.1:9150. Tor не является частью исходного кода
Obhod; условия распространения Tor и его компонентов — в docs/. Перед
публикацией новой версии замените комплект на актуальный официальный.

Текущая конфигурация по умолчанию использует ванильные мосты из tor.bridges.
