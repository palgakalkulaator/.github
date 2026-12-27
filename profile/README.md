# Palgakalkulaator

**Tasuta palgakalkulaator ja palgaarvestuse tarkvara Eesti ettevõtetele.**

[palgakalkulaator.ee](https://www.palgakalkulaator.ee) · [English](https://www.palgakalkulaator.ee/en) · [Kasutusjuhend](https://tugi.palgakalkulaator.ee) · [Proovi tasuta](https://app.palgakalkulaator.ee/signup)

## Tasuta palgakalkulaator

[palgakalkulaator.ee](https://www.palgakalkulaator.ee) arvutab netopalga, brutopalga, tööandja kulu ja kõik maksud. Kalkulaator on tasuta ja ilma registreerimata. Arvestus kasutab kehtivaid maksumäärasid ja toetab aastaid 2024–2027.

<a href="https://www.palgakalkulaator.ee"><img src="images/kalkulaator.png" alt="Palgakalkulaator: brutopalgast netopalga ja tööandja kulu arvutamine" width="800"></a>

- Arvuta tööandja kulust, brutopalgast või netopalgast
- Sotsiaalmaksu minimaalne kuumäär
- Maksuvaba tulu (muudetav)
- Tööandja ja töötaja töötuskindlustusmakse
- Kogumispension 0%, 2%, 4% või 6%
- Palgalehe koostamine PDF-ina
- Riigipühad ja tööajafond iga kuu kohta
- [MCP server](https://www.palgakalkulaator.ee/mcp-server), et AI-assistendid (Claude, ChatGPT jt) saaksid palka ja tööajafondi arvutada

## Palgaarvestus 5 minutiga

Kalkulaatori kõrval on [Palgakalkulaator](https://www.palgakalkulaator.ee/palgaarvestus/lahendus) ka automatiseeritud palgaarvestuse tarkvara. See aitab ettevõtetel hallata töötajate palgaarvestust, puudumiste registreerimist, TSD deklaratsiooni ja Statistikaameti aruande koostamist. Palgakalkulaator muudab ajakuluka protsessi lihtsaks ja kiireks.

<table>
  <tr>
    <td width="50%"><img src="images/automatiseeritud.png" alt="Palgaarvestuse kinnitamine"></td>
    <td width="50%"><img src="images/maksuametile.png" alt="TSD deklaratsiooni esitamine Maksuametile"></td>
  </tr>
  <tr>
    <td><b>Maksimaalselt automatiseeritud.</b> Palk ja maksud arvutatakse ise, sina kinnitad.</td>
    <td><b>Andmepõhine aruandlus Maksuametile.</b> TSD liigub masinast masinasse, e-MTA-sse sisse logimata.</td>
  </tr>
  <tr>
    <td><img src="images/statistikaametile.png" alt="Aruande esitamine Statistikaametile"></td>
    <td><img src="images/iseteenindus.png" alt="Töötaja iseteenindusportaal"></td>
  </tr>
  <tr>
    <td><b>Andmepõhine aruandlus Statistikaametile.</b> Palga- ja tööjõuandmed lähevad automaatselt, käsitsi küsimustikke pole.</td>
    <td><b>Iseteenindusportaal.</b> Töötaja näeb palgalehti ja puhkuse jääki ning esitab puudumise taotlused.</td>
  </tr>
</table>

**Võimalused**

- Töötajate haldus läbi liidestuse Töötamise registriga
- Paindlik lepingute haldus
- Puudumiste liidestus Tervisekassaga
- Kinnipidamiste haldamine
- Automaatne palgaarvestus ja maksude arvutamine
- Väljamaksete genereerimine pangale või liidestuse kaudu
- TSD deklaratsiooni automaatne koostamine
- Statistikaameti aruande genereerimine
- Palgaassistent: AI-abiline otse rakenduses

**Palgaarvestuse protsess**

1. Töötajate ja lepingute info tuleb Töötamise registrist
2. Lepingupõhised lisatasud
3. Põhipalk, puudumised (töötajaportaalist) ja preemiad arvestatakse automaatselt
4. Palga ja maksude arvutamine
5. Ülevaatus ja kinnitamine
6. Väljamaksed töötajatele ja kinnipidamiste tasumine
7. TSD deklaratsiooni automaatne koostamine
8. Statistikaameti aruande automaatne koostamine

[Proovi tasuta](https://app.palgakalkulaator.ee/signup) · [Hinnastus](https://www.palgakalkulaator.ee/hinnastus) · [Raamatupidamisbüroodele](https://www.palgakalkulaator.ee/raamatupidamisburoole)

## Kasutusjuhend

[tugi.palgakalkulaator.ee](https://tugi.palgakalkulaator.ee) on Palgakalkulaatori juhend: kuidas töötajaid hallata, palka arvestada, väljamakseid teha ja aruandeid esitada. Juhend on ka Markdownina ja [llms.txt](https://tugi.palgakalkulaator.ee/llms.txt) kujul AI-tööriistadele.

<a href="https://tugi.palgakalkulaator.ee"><img src="images/kasutusjuhend.png" alt="Palgakalkulaatori kasutusjuhend" width="800"></a>

Küsimused: [support@palgakalkulaator.ee](mailto:support@palgakalkulaator.ee)

## Tehnoloogia

- [Astro](https://astro.build/) ja [React](https://react.dev/)
- [Tailwind CSS](https://tailwindcss.com/)
- [Cloudflare Workers](https://workers.cloudflare.com/) paigaldus
- [Hono](https://hono.dev/) ja [Zod](https://zod.dev/) arvutuse API jaoks
- [Model Context Protocol](https://modelcontextprotocol.io/) AI-assistentide jaoks
- [React PDF](https://react-pdf.org/) palgalehe genereerimiseks
- [Vitest](https://vitest.dev/) testid
