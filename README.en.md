[Lee esta página en español](README.md)

# turbo_net

A web page to find out how fast your internet connection is.

**[Open turbo_net](https://svn11x.github.io/turbo_net/)**

![The turbo_net page, in Spanish, before a test, with the meter at zero, the start button and the result boxes.](docs/images/capture-meter.en.svg)

## The idea in one minute

A video call keeps cutting out and you do not know if your internet is the problem.

With turbo_net you measure it:

1. **🌐 Open** the page.
2. **▶️ Press** **Iniciar test completo** (start the full test) and wait.
3. **📊 Read** the speed and the rating.
4. **📋 Copy** the result if you want to send it.

The page keeps your last six results in your browser.

## Words you will find

| Word | What it means |
| --- | --- |
| Mbps | Millions of bits per second. More is faster. |
| Ping | How long the network takes to answer. Less is better. |
| Jitter | How much that time changes from one try to the next. |

## Quick start

There is nothing to install: [open the page](https://svn11x.github.io/turbo_net/) and press **Iniciar test completo**. The page is in Spanish. At the end **Prueba finalizada** (test finished) appears, with download, upload, ping and jitter.

The test uses data. It is about 13 MB in the light mode, 31 in the recommended one and 52 in the intensive one. Keep that in mind if your plan is limited.

## One step further: what happens inside

![The test first measures how long the network takes to answer, then the download speed and last the upload speed.](docs/images/how-it-works.en.svg)

The test measures the response first, then the download and last the upload. For that it sends and receives data from a server of Cloudflare, a company that offers internet services. The result depends on your network at that moment and is approximate.

The box **Pérdida HTTP** (HTTP loss) counts the requests of the first part that failed.

## Go deeper

[Reference](docs/reference.md), in Spanish: the files of the project and how to publish it.

## Contributing

Propose a change with a pull request on GitHub.

## License

No license was chosen yet, so the rights stay with the author.
