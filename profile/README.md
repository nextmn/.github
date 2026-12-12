NextMN (Next Mobile Network) is a collection of experimental softwares related to Mobile Networking.
They are intended to work in cooperation with other network functions such as [Free5GC](https://github.com/free5gc)'s ones, using [Docker Compose](https://github.com/docker/compose).

> [!IMPORTANT]
> A **[testbed repository](https://github.com/nextmn/testbed)** integrating it all is available.
> 
> If you want to reproduce the experiment, follow the [_Getting Started_ instructions](https://github.com/nextmn/testbed?tab=readme-ov-file#getting-started) to install the testbed, and refer to the [wiki](https://github.com/nextmn/testbed/wiki) for further documentation (customisation of the testbed parameters, commands available, etc.).

<details closed><summary>Source repositories for Docker Images</summary>
<ul>
<li><a href="https://github.com/louisroyer-docker/base-irit"><code>louisroyer-docker/base-irit</code></a>: Base image</li>
<li><a href="https://github.com/louisroyer-docker/free5gc"><code>louisroyer-docker/free5gc</code></a>: Free5GC's NF</li>
<li><a href="https://github.com/louisroyer-docker/nextmn"><code>louisroyer-docker/nextmn</code></a>: NextMN</li>
<li><a href="https://github.com/louisroyer-docker/ueransim"><code>louisroyer-docker/ueransim</code></a>: UERANSIM</li>
<li><a href="https://github.com/louisroyer-docker/free5gc-populate"><code>louisroyer-docker/free5gc-populate</code></a>: configure Free5GC's database</li>
<li><a href="https://github.com/louisroyer-docker/docker-setup"><code>louisroyer-docker/docker-setup</code></a>: configure ip routes inside container</li>
<li><a href="https://github.com/louisroyer-docker/network-debug"><code>louisroyer-docker/network-debug</code></a>: tools to debug containers</li>
</ul>
</details>

<details closed><summary>More infos</summary>
<ul>
  <li>Organization owner: <a href="https://github.com/louisroyer">Louis Royer</a></li>
  <li>Organization profile picture credits: <a href="https://commons.wikimedia.org/wiki/File:Pirate_Flag.svg">Oren neu dag, CC-BY-SA-3.0</a></li>
</ul>
</details>

## Related work
- Louis Royer, Emmanuel Lavinal, and Emmanuel Chaput. 2023. [Using SRv6 to access Edge Applications in 5G Networks](https://doi.org/10.1145/3630202.3630231).
- Louis Royer, Emmanuel Lavinal, and Emmanuel Chaput. 2025. [SR4MEC: Enabling Flexible and Scalable Edge Computing in 5G Networks](https://doi.org/10.1109/ICC52391.2025.11160998).
- Louis Royer, Emmanuel Lavinal, and Emmanuel Chaput. 2026. [Mobility-Aware Edge Rebinding in 5G Networks using SR4MEC](https://doi.org/10.1109/WiMob70978.2026.11777873)
- Louis Royer. 2026. [Architecture de contrôle pour l’intégration de l’_edge computing_ dans les réseaux mobiles 5G](https://doi.org/10.70675/e9cb375dz1e95z457dzbf8fz00d325854f14) \[A Control Architecture for Integrating Edge Computing into 5G Networks\] (PhD thesis in French). 
