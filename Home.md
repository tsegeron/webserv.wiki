Some notes will stay here while I'll be doing this project, after it's done I'll try not to forget to make a good looking paper.

We're able to select polling between select, poll, epoll, kqueue. Since we do this project on MacOS and for optimization purposes, we chose kqueue [(man)](https://www.freebsd.org/cgi/man.cgi?kqueue). About select/poll/epoll/kqueue you can read [here (ru)](https://habr.com/ru/company/infopulse/blog/415259/), [here (en)](https://nima101.github.io/io_multiplexing) and there about [kqueue advantages (ru)](https://www.opennet.ru/base/dev/kqueue_vs_epoll.txt.html).
[Useful paper](https://nima101.github.io/kqueue_server) about kqueue implementation in writing bidirectional streaming server.

About I/O operations [here](https://ru.wikipedia.org/wiki/%D0%90%D1%81%D0%B8%D0%BD%D1%85%D1%80%D0%BE%D0%BD%D0%BD%D1%8B%D0%B9_%D0%B2%D0%B2%D0%BE%D0%B4-%D0%B2%D1%8B%D0%B2%D0%BE%D0%B4)
