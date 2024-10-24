# Libroteka

## Introducción 📖
En este proyecto, el objetivo es poder fomentar y desarrollar las habilidades y la experiencia de un desarrollador web, bajo el marco de metodología ágil - Scrum y además poder trabajar como equipo en una aplicación móvil (app mobile). 
Para lograrlo, estamos diseñando una aplicación en línea que permitirá a los usuarios buscar, filtrar y encontrar libros de su elección a través de búsquedas personalizadas. Este manual tiene como objetivo analizar y documentar las necesidades funcionales del sistema a desarrollar, identificando los requisitos y las necesidades actuales de los usuarios.
Estableceremos prioridades para garantizar que el sistema final se ajuste a las necesidades del usuario y cumpla con los estándares deseados.

## Infraestructura🏭

![image](https://github.com/user-attachments/assets/f0f0ab75-9af3-4897-a297-80470cd2aa81)

Breve descripcion:
Exisiten dos ambientes:
- Produccion

En este ambiente se reflejan todos los cambios de la rama Main de Github a través de un webhook. Se realiza un build de la aplicación Backend, se realizan los checks necesarios y se usa la instancia de MySQL necesaria para que la aplicacion corra. "Koyeb" es usado para desplegar la instancia del Backend, mientras que "Railway" se usa para el despliegue de la isnitancia MySQL.

### IMPORTANTE
Al ser capas gratuitos de dichos servicio (Koyeb y Railway), estas instancias se configuraron para que cuando exista inactividad se SUSPENDEN. Es por ello que si no hay usuarios usando la app, la proxima interaccion (Login, Registro, etc) puede fallar. Basta de intentar nuevamente despues de unos segundos para solucionarlo.
- Desarrollo

En este ambiente se trabaja de manera completamente local. El backend corre en modo desarrollo, no se buildea el backend. La base de datos es local también, y no infiere o initeractua con la DB en producción.

## Desarrolladores <img src="https://media.giphy.com/media/WUlplcMpOCEmTGBtBW/giphy.gif" width="30"> 

<table align="center" style="border-collapse: collapse; width: 100%; max-width: 1200px;">
   <tbody align="center">
      <tr>
        <td width: "25%" padding: "10px">
          <div align="center">
            <a href="https://www.linkedin.com/in/germán-gustavo-cano/" target="_blank" rel="author">
              <img src="https://media.licdn.com/dms/image/v2/D4D03AQGsyKaJ_gB18A/profile-displayphoto-shrink_200_200/profile-displayphoto-shrink_200_200/0/1715265325585?e=1735171200&v=beta&t=wjgpfZ1GD_GwLa3von4FTehNGcXdeKnBf1ZvO6Z309k" width="120" />
            </a>
            <a href="https://www.linkedin.com/in/germán-gustavo-cano/" target="_blank" rel="author">
              <h4 style="margin-top: 1rem;">Cano, Germán Gustavo</h4>
              <h4 style="margin-top: 1rem;">Fullstack Developer</h4>
            </a>
            <a href="https://github.com/GERGUSCANO" target="_blank">
              <img src="https://img.shields.io/static/v1?style=for-the-badge&message=GitHub&color=000000&logo=GitHub&logoColor=FFFFFF&label=" />
            </a>
            <a href="https://www.linkedin.com/in/emilce-robles/" target="_blank">
              <img src="https://img.shields.io/badge/linkedin%20-%230077B5.svg?&style=for-the-badge&logo=linkedin&logoColor=white" />
            </a>
          </div>
        </td>
        <td style="width: 25%; padding: 10px;">
          <div align="center">
            <a href="https://www.linkedin.com/in/romina-sol-haag/" target="_blank" rel="author">
              <img width="120" src="https://media.licdn.com/dms/image/v2/D4D03AQFnsDEiG0B-4A/profile-displayphoto-shrink_200_200/profile-displayphoto-shrink_200_200/0/1678475039581?e=1735171200&v=beta&t=DTUmciFOv3_mfVD311PFqfDOqcVN5-2YRGQBPn5nyeI" />
            </a>
            <a href="https://www.linkedin.com/in/romina-sol-haag/" target="_blank" rel="author">
              <h4 style="margin-top: 1rem;">Haag, Romina Sol</h4>
              <h4 style="margin-top: 1rem;">QA, Fullstack Developer</h4>
            </a>
            <a href="https://github.com/rominasolhaag" target="_blank">
              <img src="https://img.shields.io/static/v1?style=for-the-badge&message=GitHub&color=000000&logo=GitHub&logoColor=FFFFFF&label=" />
            </a>
            <a href="https://www.linkedin.com/in/romina-sol-haag/" target="_blank">
              <img src="https://img.shields.io/badge/linkedin%20-%230077B5.svg?&style=for-the-badge&logo=linkedin&logoColor=white" />
            </a>
          </div>
        </td>
        <td style="width: 25%; padding: 10px;">
          <div align="center">
            <a href="https://www.linkedin.com/in/giuliana-gesto/" target="_blank" rel="author">
              <img style="border-radius: 50%; border: 2px, black, solid;" width="120" src="https://media.licdn.com/dms/image/v2/D4D03AQEac4ooYAclQA/profile-displayphoto-shrink_200_200/profile-displayphoto-shrink_200_200/0/1703026272818?e=1735171200&v=beta&t=TLg26MY-6FAAfjmVK08cUVlFWImS-ypeZDQbITwH4GA" />
            </a>
            <a href="https://www.linkedin.com/in/giuliana-gesto/" target="_blank" rel="author">
              <h4 style="margin-top: 1rem;">Gesto, Giuliana</h4>
              <h4 style="margin-top: 1rem;">Fullstack Developer</h4>
            </a>
            <a href="https://github.com/gsgesto" target="_blank">
              <img src="https://img.shields.io/static/v1?style=for-the-badge&message=GitHub&color=000000&logo=GitHub&logoColor=FFFFFF&label="/>
            </a>
            <a href="https://www.linkedin.com/in/giuliana-gesto/" target="_blank">
              <img src="https://img.shields.io/badge/linkedin%20-%230077B5.svg?&style=for-the-badge&logo=linkedin&logoColor=white" />
            </a>
          </div>
        </td>
        <td style="width: 25%; padding: 10px;">
          <div align="center">
            <a href="https://www.linkedin.com/in/suarez-juan-pablo/" target="_blank" rel="author">
              <img style="border-radius: 50%; border: 2px, black, solid;" width="120"
                src="https://media.licdn.com/dms/image/v2/C4D03AQFHg2_6Q98BXg/profile-displayphoto-shrink_200_200/profile-displayphoto-shrink_200_200/0/1661896299988?e=1735171200&v=beta&t=sYgC_4plriyJtQcoIW0Xrul0ptf1shbttdI1cXcS_rA" />
            </a>
            <a href="https://www.linkedin.com/in/suarez-juan-pablo/" target="_blank" rel="author">
              <h4 style="margin-top: 1rem;">Suarez, Juan Pablo</h4>
              <h4 style="margin-top: 1rem;">DevOps Engineer, Fullstack Developer</h4>
            </a>
            <a href="https://github.com/JuanPSuarez/" target="_blank">
              <img src="https://img.shields.io/static/v1?style=for-the-badge&message=GitHub&color=000000&logo=GitHub&logoColor=FFFFFF&label=" />
            </a>
            <a href="https://www.linkedin.com/in/suarez-juan-pablo/" target="_blank">
              <img src="https://img.shields.io/badge/linkedin%20-%230077B5.svg?&style=for-the-badge&logo=linkedin&logoColor=white" />
            </a>
          </div>
        </td>
      </tr>
      <tr>
        <td style="width: 25%; padding: 10px;">
          <div align="center">
            <a href="https://www.linkedin.com/in/daiana-zabala-3a5129212" target="_blank" rel="author">
              <img style="border-radius: 50%; border: 2px, black, solid;" width="120"
                src="https://media.licdn.com/dms/image/v2/C4D03AQEAghCvBIie1g/profile-displayphoto-shrink_200_200/profile-displayphoto-shrink_200_200/0/1655940256596?e=1735171200&v=beta&t=QDmUKrxvStVAZGfPGUjA0Whz9AV1xUxljXsjNUvkU64" />
            </a>
            <a href="https://www.linkedin.com/in/daiana-zabala-3a5129212/" target="_blank" rel="author">
              <h4 style="margin-top: 1rem;">Zabala, Daiana Soledad</h4>
              <h4 style="margin-top: 1rem;">Fullstack Developer</h4>
            </a>
            <a href="https://github.com/DZabala7" target="_blank">
              <img src="https://img.shields.io/static/v1?style=for-the-badge&message=GitHub&color=000000&logo=GitHub&logoColor=FFFFFF&label=" />
            </a>
            <a href="https://www.linkedin.com/in/daiana-zabala-3a5129212/" target="_blank">
              <img src="https://img.shields.io/badge/linkedin%20-%230077B5.svg?&style=for-the-badge&logo=linkedin&logoColor=white" />
            </a>
          </div>
        </td>
        <td style="width: 25%; padding: 10px;">
          <div align="center">
            <a href="https://www.linkedin.com/in/augusto-dizanzo-918482210/" target="_blank" rel="author">
              <img style="border-radius: 50%; border: 2px, black, solid;" width="120"
                src="https://media.licdn.com/dms/image/v2/D4D35AQHhyU0Yh48zfg/profile-framedphoto-shrink_400_400/profile-framedphoto-shrink_400_400/0/1710860348295?e=1730124000&v=beta&t=r77t5o02WXaO5ncjRr9XWl5U6d40Z1SqG1gVWyaE93U" />
            </a>
            <a href="https://www.linkedin.com/in/augusto-dizanzo-918482210/" target="_blank" rel="author">
              <h4 style="margin-top: 1rem;">Dizanzo, Augusto</h4>
              <h4 style="margin-top: 1rem;">Fullstack Developer</h4>
            </a>
            <a href="https://github.com/orgs/ISPC-TSDW/people/ADizanzo" target="_blank">
              <img src="https://img.shields.io/static/v1?style=for-the-badge&message=GitHub&color=000000&logo=GitHub&logoColor=FFFFFF&label=" />
            </a>
            <a href="https://www.linkedin.com/in/augusto-dizanzo-918482210/" target="_blank">
              <img src="https://img.shields.io/badge/linkedin%20-%230077B5.svg?&style=for-the-badge&logo=linkedin&logoColor=white" />
            </a>
          </div>
        </td>
        <td style="width: 25%; padding: 10px;">
          <div align="center">
            <a href="https://www.linkedin.com/in/facundo-salvatierra/" target="_blank" rel="author">
              <img style="border-radius: 50%; border: 2px, black, solid;" width="120"
                src="https://media.licdn.com/dms/image/v2/D4D03AQG8dMFLajHPrg/profile-displayphoto-shrink_200_200/profile-displayphoto-shrink_200_200/0/1728507180004?e=1735171200&v=beta&t=j2VO-8k1d6XCKwBokuVEMc6-Uf9sbqZDwYlmUpMOqSs" />
            </a>
            <a href="https://www.linkedin.com/in/facundo-salvatierra/" target="_blank" rel="author">
              <h4 style="margin-top: 1rem;">Salvatierra, Walter Facundo</h4>
              <h4 style="margin-top: 1rem;">Fullstack Developer</h4>
            </a>
            <a href="https://github.com/orgs/ISPC-TSDW/people/FacKuSalvatierra" target="_blank">
              <img src="https://img.shields.io/static/v1?style=for-the-badge&message=GitHub&color=000000&logo=GitHub&logoColor=FFFFFF&label=" />
            </a>
            <a href="https://www.linkedin.com/in/facundo-salvatierra/" target="_blank">
              <img src="https://img.shields.io/badge/linkedin%20-%230077B5.svg?&style=for-the-badge&logo=linkedin&logoColor=white" />
            </a>
          </div>
        </td>
        <td style="width: 25%; padding: 10px;">
          <div align="center">
            <a href="https://www.linkedin.com/in/valentina-tommasini/" target="_blank" rel="author">
              <img style="border-radius: 50%; border: 2px, black, solid;" width="120" src="https://media.licdn.com/dms/image/v2/C5603AQHUlXB1TUEDQQ/profile-displayphoto-shrink_200_200/profile-displayphoto-shrink_200_200/0/1631065741417?e=1735171200&v=beta&t=KsP3Mp7N2Udil4k8XHlEXB95Eoemlb5JyTodariTG0M" />
            </a>
            <a href="https://www.linkedin.com/in/valentina-tommasini/" target="_blank" rel="author">
              <h4 style="margin-top: 1rem;">Tommasini, Valentina</h4>
              <h4 style="margin-top: 1rem;">Fullstack Developer</h4>
            </a>
            <a href="https://github.com/orgs/ISPC-TSDW/people/valetommasini" target="_blank">
              <img src="https://img.shields.io/static/v1?style=for-the-badge&message=GitHub&color=000000&logo=GitHub&logoColor=FFFFFF&label="/>
            </a>
            <a href="https://www.linkedin.com/in/facundo-salvatierra/" target="_blank">
              <img src="https://img.shields.io/badge/linkedin%20-%230077B5.svg?&style=for-the-badge&logo=linkedin&logoColor=white"/>
            </a>
          </div>
        </td>
      </tr>
    </tbody>
  </table>
