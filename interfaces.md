# Protein-protein interactions

Analizar las interacciones proteína-proteína a nivel atómico es fundamental para dilucidar los principios que rigen las interacciones involucradas en el reconocimiento proteína-proteína.


## 2002_Chakrabarti:

Se analizaron las características de las interfaces proteína-proteína utilizando grandes conjuntos de datos del Protein Data Bank (PDB): se hizo una comparación de interfaces con núcleos de proteínas y superficies sin interface. Los resultados mostraron que las interfaces difieren de los núcleos de proteínas y las superficies sin interfaz en la composición de residuos, la entropía de secuencia y la estructura secundaria. 

- Se divide la proteína en: interface, núcleo de proteína y superficie sin interface.

- El área de interface es el área oculta (o enterrada) en la interacción, medida como la suma del área de superficie accesible al solvente (ASA) de las proteínas de los dos componentes menos la del complejo. 

- Lo Conte y col. (199) han observado que la mayoría de los complejos proteína-proteína entierran un área de superficie de interface en el rango de 1200-2000 A2 y definieron a las interfaces que tienen esa caracteristica como "tamaño estándar".

- Se identificaron otros procesos de reconocimiento que pueden involucrar más de un "parche" de interacción en la superficie de la proteína. Para identificar tales parches, se agruparon los átomos de la interface por el método de enlace promedio. Se seleccionó una distancia umbral de 15 A (sobre la base de la distancia máxima entre dos átomos de una interface de tamaño estándar, que es de aproximadamente 30 A). Se obtuvieron resultados muy similares con umbrales en un rango de 13-18 Å. El algoritmo de agrupamiento se puede consultar en: Johnson RA, Wiechert DW. Applied multivariate statistical analysis. New Delhi: Prentice-Hall of India; 1996.

- - Estos parches están compuestos de un núcleo y un borde; solo los residuos del núcleo muestran una composición distinta de la del resto de la superficie. El borde se interpreta principalmente como el aislamiento del núcleo del parche del disolvente (especificar distancias).

- Los sitios de reconocimiento proteína-proteína son notablemente diversos en tamaño y naturaleza, pero todos comprenden al menos un parche que cubre del orden de 800 A2 en la superficie de la proteína. Un parche de reconocimiento de este tamaño incluye aproximadamente 85 átomos que pertenecen a unos 23 residuos, la mitad de los cuales son parte del núcleo y tienen una composición de aminoácidos distintiva (mostrar qué residuos son). 

-Hay un mayor número de residuos hidrófobos, particularmente residuos aromáticos, en las interfaces, y las interacciones aparentemente favorecidas en las interfaces incluyen los pares de carga opuesta y los pares hidrófobos. 

-Los pares Pro-Trp están sobre representados en interfaces, presumiblemente debido a geometrías favorables. 

______

2005_Deremble:

-Otra propiedad bien caracterizada de las interfaces es la existencia de residuos llamados "puntos calientes" o "hot spots", cuyo papel es contribuir a la formación y estabilización del complejo. Se ha demostrado que los puntos calientes de residuos polares en las interfaces de unión están correlacionados con la conservación de la estabilidad. El número de tales residuos parece ser proporcional al tamaño de la interface, lo que sugiere un modo de reconocimiento basado en un conjunto de sitios de interacción específicos separados por áreas menos selectivas; esto podría ayudar a que la interface sea flexible. 

- Una particularidad final de las interfaces de proteínas que se ha sugerido recientemente es la existencia de los llamados residuos de "anclaje" ("anchor"), capaces de unirse a bolsas específicas en la proteína objetivo y crear un estado intermedio débil que puede convertirse rápidamente en el complejo final.

- Las simulaciones de dinámica molecular sugieren que los residuos de anclaje adoptan conformaciones similares en el complejo y en la proteína aislada correspondiente, aunque esto puede no reflejarse en sus conformaciones en las estructuras cristalinas de la proteína debido al empaquetamiento o los efectos ambientales.

- Propiedades fisicoquímicas que predicen interacciones obligatorias y transitorias.

- Un análisis relacionado ha demostrado que una combinación de área de interface no polar y la fracción de átomos enterrados puede distinguir interfaces específicas de proteína-proteína de interacciones de empaque de cristal con áreas de superficie similares.

- Se considera que un par de cadenas de la proteína interactúan si el área enterrada en una cadena es de al menos 200 A2 (2005-Deremble). 

- En el caso de un complejo de varias proteínas, cuando la interface entierra <2000 Å 2 de la superficie de la proteína, los sitios de reconocimiento generalmente forman un único parche en la superficie de cada proteína componente.


______
 
2008_Honavar

- Las dos superficies de una interface proteína-proteína generalmente muestran altos grados de complementariedad geométrica y química. También se cree que las fuerzas electrostáticas juegan un papel importante en las interacciones proteína-proteína. Varios estudios han demostrado que las interfaces están sesgadas en la composición de residuos y los contactos entre residuos. Miyazawa y Jernigan (Miyazawa S, Jernigan RL. Macromolecules. 1985;18:534–552) desarrollaron un método para extraer potenciales entre residuos de frecuencias de contactos entre diferentes residuos en proteínas. Más tarde, Keskin et al.(Keskin O, Bahar I, Badretinov AY, Ptitsyn OB, Jernigan RL. Protein Sci. 1998;7:2578–2586) mostró que los potenciales de fuerza media para las interacciones entre residuos se mantienen tanto para las interacciones intramoleculares como intermoleculares. El importante papel de las fuerzas hidrófobas en las interacciones proteína-proteína ha sido confirmado por varios investigadores. Sin embargo, un estudio realizado por Ben-Naima A. (J Chem Phys. 2006;125:24901) indica que es el efecto hidrofílico más que el hidrofóbico el que hace la mayor contribución a la asociación proteína-proteína. Otra propiedad bien caracterizada de las interfaces es la existencia de residuos de "punto caliente", que son los residuos que hacen las mayores contribuciones a la formación del complejo.

- Interacciones obligatorias y transitorias


2006_Kleber

- Descriptores que explican la naturaleza de los diferentes complejos proteína-proteína. En este trabajo, los autores realizaron la Clasificación de las interfaces de proteínas con algoritmos de aprendizaje automático. Aplicaron cuatro algoritmos de aprendizaje automático diferentes: Máquinas de vectores de soporte, árboles de decisión, vecinos más cercanos K y algoritmo Naïve Bayes en combinación con tres métodos de selección de características, filtro, envoltura y algoritmos genéticos, para extraer características discriminatoria de los complejos proteína-proteína. Para comparar los complejos proteína-proteína entre sí, los autores representaron las características fisicoquímicas de sus interfaces de cuatro maneras diferentes, utilizando dos vectores de contacto atómico diferentes, vectores potenciales de pares de DrugScore y vectores descriptores SFCscore. Clasificaron dos conjuntos de datos diferentes: (A) 172 complejos proteína-proteína que comprenden 96 monómeros, formando contactos reforzados por el entorno de empaque cristalográfico (contactos de cristal) y 76 complejos de homodímeros biológicamente funcionales; (B) 345 complejos proteína-proteína que contienen 147 complejos permanentes y 198 complejos transitorios. Pudieron clasificar correctamente hasta el 94.8% del empaque forzado / funcional y hasta el 93.6% de los complejos permanentes / transitorios. Además, pudieron extraer características relevantes de los diferentes complejos proteína-proteína e introducir un enfoque para calificar la importancia de las características extraídas.


2018_Keskin

- Interfaces

Los residuos de la interface incluyen residuos cercanos y residuos en contacto. Los residuos de contacto se definen como dos residuos de diferentes cadenas cuya distancia entre dos átomos cualquiera de dos proteínas es menor que la suma de sus radios de van der Waals más 0.5 Å; un residuo cercano es aquel que está más cerca de 6 Å a un residuo que interactúa con la misma cadena.

Transientes y permanentes

No todo lo que se une establece interacción...

- Pockets y cavidades

- Puntos calientes

Un punto caliente o hot spot esta definido como un residuo que al ser mutado por alanina causa un incremento de más de 2 kcal/mol en la energía de unión.

Residuos como Tyr, Arg o Trp son más favorables para ser hot spots debido a su tamaño y conformación.

Los hot spots están rodeados de residuos de aminoácidos energeticamente menos favorables que forman las denominadas juntas tóricas (O-rings) y que los protegen de las moléculas de solvente. La llamada teoría de la junta tórica explica que los residuos que contribuyen más a la energía libre de unión estén en gran medida protegidos del contacto con solventes, y posean un área de solvente (ASA) baja o nula.

Existe una correlación entre el área accesible al solvente de un residuo y su contribución a la energía libre de unión: residuos más ocultos contribuyen más a la energía de unión; aunque esta correlación no es suficiente para definir un residuo como hot spot.

Las drogas dirigidas a los puntos calientes en las interfaces de proteínas aumentan la posibilidad de unirse a la interface y establecer una interacción estable.

+ Hot spots energéticamente relevantes
+ Residuos conservados
+ Forman sitios de unión complementarios con otras proteínas
+Las regiones de unión que establecen son reconocidas por otros ligandos, en cuyo caso se denominan sitios de unión a drogas (sitios drogables).
 

- Regiones calientes (Hot regions)

Las regiones calientes o zonas densamente pobladas con hot spots contribuyen en mayor proporción a la especificidad de las interfaces proteícas y a su energía libre de unión.

- Regiones calientes: Subset de residuos pertenecientes a las interfaces que contribuyen en mayor proporción a la energía de unión y que no se encuentran distribuidos al azar sino en clusters caracteristicos densamente empaquetados (regiones calientes).

Diversos estudios revelan que las interfaces que carecen de puntos calientes no pueden lograr una alta afinidad hacia sus compañeros de unión: proteínas o medicamentos específicos. Una sola mutación en un solo punto caliente puede abolir completamente la interacción. Los métodos computacionales confirman la relación entre los puntos calientes y la drogabilidad (**) 



 
______

Los criterios de predicción como accesibilidad solvente, conversación y potenciales de contacto se integran al algoritmo HotPoint de la siguiente manera. El ASA de cada residuo se calcula utilizando Naccess [80] en estado de monómero y en estado complejo tanto para el entrenamiento como para los conjuntos de prueba. Luego, estos ASA se convierten en accesibilidad relativa que indica la diferencia relativa de ASA entre el estado complejo y el monómero. La conservación de residuos se encuentra mediante el algoritmo Rate4Site (R4S).





2016_Scott

Ciertas clases de PPI son susceptibles de inhibición por moléculas pequeñas; típicamente, estos inhibidores interrumpen la interacción entre una proteína globular y una sola cadena peptídica en la proteína asociada al unirse a los bolsillos en la superficie de la proteína globular. Los PPI se pueden clasificar en grupos basados en elementos estructurales comunes tanto en la proteína globular como en la cadena peptídica.
En particular, la presencia de características estructurales secundarias dentro de la cadena peptídica, como las hélices α y las cadenas β, tiene ramificaciones importantes para el diseño de inhibidores que funcionan imitando y desplazando estos péptidos.


Un desarrollo crítico en la comprensión de los PPI fue la comprensión de que las interacciones impulsan la afinidad de un par de proteínas.
no se distribuyen de manera uniforme en sus superficies. Por el contrario, ciertos residuos o regiones, denominados puntos calientes, son en gran parte responsables de impulsar la unión. Esto se puede explorar experimentalmente mediante un proceso conocido como escaneo de alanina o análisis de puntos calientes 3,4, que investiga el efecto de mutar secuencialmente residuos de aminoácidos a Ala (o mutar residuos de Ala a Gly) sobre la afinidad de un par de proteínas. Dentro de la literatura, existe cierta ambigüedad en cuanto a si un punto caliente debe ser un residuo específico o si también puede referirse a un grupo de residuos, como los que dan lugar a un bolsillo, a veces llamado región caliente. Para mayor claridad, hemos optado por utilizar los términos "residuos de puntos calientes" y "bolsas de puntos calientes" para aclarar el
naturaleza del punto caliente al que nos referimos.

El área de superficie enterrada para las interfaces PPI para las cuales se han descubierto inhibidores varía entre 1,000-6,000 A2 (REF. 5). Por debajo de 2.000 A2, la superficie de interacción total generalmente se limita a un solo parche, mientras que las interacciones más grandes generalmente se componen de varios parches, separados por residuos expuestos al solvente. No existe una correlación simple entre el área de superficie total enterrada tras la complejación y la afinidad de unión; Los puntos calientes contribuyen desproporcionadamente a una mayor energía de unión que otras áreas. El análisis de los datos de escaneo de alanina indica una preferencia por Trp, Tyr y Arg como residuos de punto caliente. En menor medida, los residuos polares Asp y His también se enriquecen. Se ha propuesto que los puntos calientes interactúan cooperativamente y tienden a no distribuirse de manera uniforme sobre la interfaz, sino que se agrupan dentro de grupos locales muy apretados. Como era de esperar, se identificaron residuos de puntos calientes
de los estudios de escaneo de alanina se conservan estructuralmente. En superficies proteicas expuestas, la conservación de un residuo Trp y, en menor medida, residuos Phe o Met, se correlaciona con un sitio de unión a PPI. Una mayor frecuencia de Trp y Tyr en las interfaces PPI en comparación a superficies proteicas expuestas a solventes también se ha informado. Un análisis de Hu et al. encontró un patrón similar, pero también destacó la propensión a los aminoácidos polares, como Arg, Asp e His, en las interfaces PPI. La importancia de las interacciones polares en los IBP también se ha reconocido y discutido.


2015_Vajda

El análisis de los puntos calientes de energía de unión en las superficies de proteínas puede proporcionar información crucial sobre las perspectivas de una aplicación exitosa del descubrimiento de fármacos basado en fragmentos (FBDD), y si un golpe de fragmento puede avanzar a un ligando similar a fármacos de alta afinidad. El factor clave es la fuerza del punto de mayor clasificación y qué tan bien lo complementa un fragmento dado. Mostramos que los datos publicados son suficientes para proporcionar una comprensión sofisticada y cuantitativa de cómo los puntos calientes se derivan de una estructura 3D de proteínas, y cómo su fuerza, número y disposición espacial rigen el potencial de un sitio de superficie para unirse a fragmentos de mayor tamaño. ligandos Esta mejor comprensión proporciona una guía importante para la aplicación efectiva de FBDD en el descubrimiento de fármacos.















