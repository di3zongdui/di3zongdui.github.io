---
layout: default
title: "A Laser's Tuning Road: From Toronto to Shenzhen"
description: "A report from the finals of the 10th China (Shenzhen) International Competition: Pilot Photonics, a Toronto-division photonic integration project, its monolithic InP tunable laser, and what it takes to build a China team."
lang: en
---

# A Laser's Tuning Road: From Toronto to Shenzhen

![Pilot Photonics co-founder and CTO presenting at the finals of the 10th China (Shenzhen) Innovation & Entrepreneurship International Competition](https://di3zongdui.github.io/knowledge_base/images/shenchuang02_pilot_photonics.jpg)

By George Guo, Senior Vice President, CGL Group; Judge, 10th China (Shenzhen) Innovation & Entrepreneurship International Competition Finals

Before a machine can measure distance, it needs light it can tune. A car gauging the speed and gap of the vehicle ahead, a phone reading the three-dimensional shape of a face: both send light out and read what comes back. One route is frequency-modulated continuous-wave (FMCW) LiDAR. The laser frequency sweeps continuously, the returning light overlaps a reference beam, and distance and velocity are calculated from the beat frequency.

The hard part is the light source. In April 2024, Nature Communications published a study from EPFL in Switzerland and Purdue University in the United States. The researchers built a laser, drive circuits, and an optical amplifier into a system compatible with wafer processes, reaching 10-centimeter-class accuracy at 10 meters and a 50 kHz sampling rate. The route places three demands on the light source: coherence, frequency agility, and optical intensity.

Back at the finals of this year's Shenzhen International Competition, one pitch page lands squarely on this line.

The stage screen is blue. The project name, Pilot Photonics, sits at the center; a line beneath it gives the speaker's title: co-founder and chief technology officer. He stands before the screen in a gray suit, a clicker in his hand.

The project builds photonic integrated chips. Its full name on the pitch page is Pilot Photonics Limited, and the page lists the division as Toronto, Canada. Photonic integration means putting lasers, modulators, waveguides, and photodetectors on the same chip. In public reports, the company is headquartered in Dublin, Ireland, and serves communications, automotive, and aerospace markets.

Pilot Photonics' tunable laser uses a monolithic indium phosphide (InP) process, with active regions and passive waveguides on the same substrate. In 2023, at SPIE Photonics West in San Francisco, the company launched a widely tunable laser module: more than 30 nm of tuning in the C or O band, a 150 kHz linewidth, and nanosecond-scale switching.

The pitch page also carries an older photo: the venue of the Huawei Future Optical Technology Summit 2024, labeled "3× Invited Speaker," noting that this CTO has been invited to speak three times. The company started in optical communications, and both its lasers and its optical frequency comb sources grew out of that line.

![The Huawei Future Optical Technology Summit 2024 venue, as shown on the Pilot Photonics pitch page](https://di3zongdui.github.io/knowledge_base/images/shenchuang02_huawei_summit.jpg)

*The photo of the Huawei Future Optical Technology Summit 2024 venue, reproduced on the Pilot Photonics pitch page shown at this year's finals*

## One laser, three things at once

**For 3D sensing, a tunable laser is a ruler whose scale can be changed.** 3D sensing sweeps a laser's frequency and times the reflection to measure distance. The narrower the linewidth, the longer the coherence length, and the farther it can measure. The wider the tuning range, the closer the two points it can tell apart, and the higher the resolution. The faster the tuning, the shorter each scan, and the higher the frame rate.

In semiconductor lasers, these three have long pulled against one another. Tuning the wavelength by injection current is fast, but changing the current also changes the carrier density, which broadens the linewidth. Tuning by temperature narrows the linewidth, but the thermal response is slow.

Pilot Photonics moves the tuning to an electro-optic method: a reverse bias is applied to the tuning section, dark current stays in the milliampere range, and the wavelength follows the voltage, with nanosecond switching and the linewidth held at 150 kHz. The company also makes optical frequency combs: one light source delivers four phase-matched wavelengths and can replace up to four integrated tunable lasers. That is where the project's edge lies: wide tuning, narrow linewidth, and fast switching brought onto a single monolithic InP chip.

From the judges' seat, I look at a project like this for two things: the temperature and drive conditions under which the figures were measured, and how consistent the devices are in volume. What module makers downstream need is for every light source in a batch to land in the same window.

## Hard because fast, precise, and stable must hold at once

The difficulty has three layers. At the material layer, InP emits light, but building active regions and low-loss passive waveguides on the same wafer leaves a narrow process window; etching, regrowth, and metal contacts all pull on the final optical loss. At the packaging layer, chip-to-fiber alignment must be held to sub-micron error and still survive temperature cycling.

At the system layer, FMCW requires the frequency to change linearly with time. The faster the sweep, the harder linearity is to hold; nonlinearity blurs the range measurement, and drive waveforms and calibration algorithms have to make up the difference. Internationally there are several approaches: piezoelectric external cavities, silicon photonic external cavities, and MEMS-tunable devices. Pilot Photonics has bet on monolithic electro-optic tuning.

A boundary has to be drawn here. The 30 nm, 150 kHz, and nanosecond switching come from the company's 2023 product launch and public reports; they are the company's own measurements, not a third-party report, and not judging data. Whether this laser has gone into a mass-produced car or phone is not stated in public materials, and I will not conclude that for it.

## Landing on an existing supply chain

The photonic integration chain has three segments. Upstream is compound semiconductor materials and process: InP substrates, epitaxial wafers, lithography, advanced packaging. Midstream is optical chips and optical modules. Downstream is communications equipment, LiDAR and 3D sensing modules, robots, automotive electronics, and consumer devices.

This project came from the Toronto division in Canada to the finals stage in Shenzhen. The finals cover seven industry tracks, and next-generation electronic information is one of them. In Shenzhen's "20+8" industry clusters, semiconductors and integrated circuits, networks and communications, and smart sensors are all on the list; the future-industry categories also name visible light communications and optical computing.

In and around Shenzhen, downstream system and module companies exist at scale. Optical communications equipment, smart terminals, intelligent connected vehicles, robots: all of them put light sources into their products, and all have teams here. During the competition, advancing overseas contestants are taken into Shenzhen's districts for industry exchanges and investment matchmaking. For an optical chip aiming at LiDAR or optical modules, the next step is to find a module maker willing to design it into the next version of its product.

## From the judges' seat: how the team gets built

Passing the technical bar only gets you a ticket in. For a photonic chip company to move from samples to volume orders, the team needs four kinds of roles. One is the technical lead who built the laser, and the volume-production lead who manages process and yield. The other is the field application engineer who designs the chip into the customer's solution, and the commercial lead who carries customers and the supply chain. Miss any one of the four, and volume production stalls at that one.

Pilot Photonics is an Irish company that came to Shenzhen from the Toronto division. For a project like this to enter China, there is no way around building a team in China. At CGL Group I work on strategic investment and founding-team building, and I have seen this step, an overseas company entering China, many times.

For an overseas project entering China, first decide what the China team is for. If it only does sales and support, two or three people are enough. If it will run design-ins with local module makers and sit with customers to tune boards, it needs local application engineers. Only when it comes to local tape-out and packaging, or local R&D, are you at the third level. Hire before the role is clear, and the people have nothing to do while customers go unanswered.

Where the team sits follows the customers. The Pearl River Delta, the Yangtze River Delta, and Wuhan all have optical module and LiDAR module companies. Put application engineers first in a city close to customers' R&D; the office does not need to be large.

The usual order of hiring is application engineers first, then a commercial lead who knows local customers, then quality and delivery, and local R&D last. For the China country head, look first among people who have done R&D or product work at local optical module, LiDAR, or communications equipment companies. They already have the trust of customers' engineering teams and have taken products through volume production. Headquarters has to give that person authority over pricing and budget; if a customer waits a week for a quote, the order goes elsewhere.

Overseas projects entering China step into several common pits. They hire a sales team first and no application engineers, then cannot answer when a customer asks for test data. The China team is treated as a liaison office, carrying lead targets but no revenue, so people arrive without a goal. Headquarters product lines direct the China team, reporting lines stretch three or four layers deep, and replies come half a beat late. Pay and options are copied from headquarters, with exercise terms and departure buybacks not written to Chinese practice, and core people leave after two years. Where the technology sits offshore and application development sits in China, IP ownership and export-control boundaries should be drawn by lawyers first, with the contract stating who owns improvements made by the local team.

## What to check next time

Next time you see a claim for a 3D sensing or LiDAR light source, do not start with how far it measures. First check whether three things are stated together: how wide the tuning range, how narrow the linewidth, and how long one sweep takes.

## What it will change

Start close to home. Phones use light to read the three-dimensional shape of a face, factory robot arms use it to keep clear of people, warehouse robots use it to gauge the distance to goods. As light sources get smaller and cheaper, these abilities will move into more devices.

Then manufacturing and computing. Automotive LiDAR needs the distance to the car ahead and how fast it is moving at the same time; FMCW can measure both in one shot and resists interference in strong light. Factory robots fitted with it avoid obstacles and grasp more accurately. In the data center, one frequency comb light source carrying four wavelengths can cut the number of lasers needed in 400G/800G coherent modules.

In industry terms, optical chips long depended on imports. Photonic integration turns the light source into a chip and pushes the process onto wafer lines; along that chain, substrates, epitaxy, packaging, and modules all grow companies. Shenzhen has system makers, module makers, and the downstream demand to put new devices into products. What this pitch page measured at the finals is one step: light moving from the lab bench to the production line.

My colleagues at CGL and I spend our days finding senior executives and building teams for semiconductor, manufacturing, and AI companies, and we have seen companies with leading technology fall behind before volume production. For a photonic chip project like this, the decisive factor in the end is organizational: whether R&D, process, packaging and test, application engineering, and customer qualification can be strung into one chain that delivers on schedule. For a company like Pilot Photonics, arriving from overseas, the move is to set aside the headquarters halo and build its own application and commercial team in China. When that team understands the customer and can make decisions on the spot, the chip has a chance to be designed into the next version of a local module maker's product. Whoever first puts the people in place along this chain, and moves decisions closest to the customer, will hold the technology lead it was first to run up.

---

*George Guo — Senior Vice President, CGL Group; Judge, 10th China (Shenzhen) Innovation & Entrepreneurship International Competition Finals*
