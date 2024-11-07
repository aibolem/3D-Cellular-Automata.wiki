https://github.com/aibolem/3D-Cellular-Automata/wiki/


2 days hჳ-way to acchive that repository:

A rose-producing cyclic cellular automaton
[432](https://english.rejbrand.se/rejbrand/article.asp?ItemIndex=432)
2017-03-20
In addition to [the generalisations](https://english.rejbrand.se/rejbrand/article.asp?ItemIndex=431) to the [standard cyclic cellular automaton](https://english.rejbrand.se/rejbrand/article.asp?ItemIndex=430) we saw yesterday, it is natural to investigate what happens if you increase a cell’s value not by one, but by two, three, or more every time it should be updated (not altering the condition). It turns out, at least for N = 24 states and the standard threshold (1), that you obtain rounded square spirals if you increase by two instead of by one:

🌹 rose вАРДი

![🌹 rose вАРДი](https://raw.githubusercontent.com/ibanknatoPrad/Tree-network-structure-generation-for-heat-conduction-by-cellular-automaton/refs/heads/main/Pictures/cyclicc24t1e1anim.gif)

https://english.rejbrand.se/rejbrand/article.asp?ItemIndex=432

![image](https://github.com/user-attachments/assets/4d46b1af-aa26-4024-9d7e-1bc8beac648b)

1.2 Получение зависимости координаты доменной границы от времени и вычисление скорости движения границы

Экспериментальная часть
1.1 Определение плоскостной компоненты градиентного магнитного поля
На Рис. 9 показана геометрия системы, состоящей из немагнитной подложки (выделена синим), образца (выделен зеленым) и постоянных магнитов, создающих градиентное магнитное поле, (серые). Зная зависимость компоненты градиентного магнитного поля Hz на нижней поверхности образца в точке с координатами (0,0,a) от координаты y Hz (0,y,a)=G⋅y, где G – величина градиентного магнитного поля (G=3,3 кЭ/см), можно определить компоненту этого поля в точке Hy (0,0,a), предполагая, что его создают равные по модулю магнитные заряды (q11l=q12l=⋯=q42r), расположенные в точках, выделенных на Рис. 9 красным цветом.

![image](https://github.com/user-attachments/assets/56f8d139-f91c-4ec6-9992-510805a2da70)

https://magn.ru/prakt/online/domain_dyn.html

https://www.polymagnet.spb.ru/kompaniya_polimagnit_spb/calc/

Калькулятор для расчета магнитной силы онлайн

![image](https://github.com/user-attachments/assets/49676dd7-584c-4249-ac3d-b26188025025)

остаточная индукция br https://ru.wikipedia.org/wiki/Остаточная_намагниченность


https://magnet-prof.ru/index.php/glossa%CC%81riy-po-magnitam.html

![image](https://github.com/user-attachments/assets/7bc01e80-6403-41fd-81f9-4edc49b43189)

https://ru.wikipedia.org/wiki/Остаточная_намагниченность

https://en.wikipedia.org/wiki/Remanence

![image](https://github.com/user-attachments/assets/eb7f517b-6822-48bc-b184-2ab4c4c33b56)


https://en.wikipedia.org/wiki/Electrical_steel

![image](https://github.com/user-attachments/assets/28535adf-dc86-44ab-8901-feb7e8756f0f)

https://en.wikipedia.org/wiki/Hysteresis

![image](https://github.com/user-attachments/assets/a3a21447-84ad-431f-8012-1deb9a55d28a)


https://en.wikipedia.org/wiki/Shape-memory_alloy

why ი? I  already answered that Question 🙋 

https://en.wikipedia.org/wiki/Titanium

Titanum with memory or *d'bARgesign* 

![Titanum](https://upload.wikimedia.org/wikipedia/commons/d/db/Titan-crystal_bar.JPG)

Degaussing sounds Дегажингсилижек Дегаувинг på vordginal PhysicChemiE enad språk

https://en.wikipedia.org/wiki/Degaussing

![image](https://github.com/user-attachments/assets/bd197bcc-3cce-4142-94c4-320da588a705)

High-temperature superconductivity

A degaussing in progress

![image](https://github.com/user-attachments/assets/27f1facf-a1bb-4a1d-b653-6a7f3505a36d)

Permanent magnet degausser

Permanent magnet degaussers use magnets made using rare earth materials. They do not require electricity for their operation. Permanent magnet degaussers require adequate shielding of the magnetic field they constantly have to prevent unintended degaussing. The need for shielding usually results in permanent magnet degaussers being bulky. When small-sized, permanent magnet degaussers are suited for use as mobile degaussers.

https://en.wikipedia.org/wiki/Magnetic_field

igen ი, wich have special form to keep magnet feeld, even if we shoot down energy from horse ი made magnet, because its form different from U;

by the way, man who whear that letter ი 241 years ago created ASSURANCE MALADIE for Every©body; I will not say his name today

![image](https://github.com/user-attachments/assets/d9b4571d-00c5-4aac-a3d0-9676db0fac7f)

&& 

# Tree network structure generation for heat conduction by Cellular Automaton

[Welcome to the Tree-network-structure-generation-for-heat-conduction-by-cellular-automaton wiki!
](https://github.com/ibanknatoPrad/Tree-network-structure-generation-for-heat-conduction-by-cellular-automaton/wiki/)

## Tree network structure generation for heat conduction by Cellular Automaton

This repo contains the codes used in the following paper entitled:
[Tree-network structure generation for heat conduction by cellular automaton, by R. Boichot, L. Luo, Y. Fan - Energy Conversion and Management, 2009](https://doi.org/10.1016/j.enconman.2008.09.003)

More exactly, this is a Matlab port of the original code made in Visual Basic for application ([very first version here](https://github.com/Raphael-Boichot/Tree-network-structure-generation-for-heat-conduction-by-cellular-automaton/tree/main/Initial%20code)) which took forever to converge (I was far from being a numerical method expert at that time). The Matlab code itself is hopefully easy to use, much faster and very optimized. Enter the filling ratio and the ratio of conductivity of two materials on a heating surface linked to a localized heat sink and it makes the conductive matter (in dark) evolve following temperature gradients. The shape obtained is not stricto sensu optimal as there is no objective function in the code but presents a very efficient design to cool a distributed heated surfaces like a computer chips, battery stacks, some parts of fuel cells, etc. Cooling effectiveness could be even more increased by using a mixed criterium between thermal gradients and temperature at the interface to guide the cellular automaton. The theoretical optimal solution to the problem must have equalized temperatures along the adiabatic borders which is not the case here, so it falls in some (beautiful) local optimum. Considering laws of Nature, it is probably an "enough" solution regarding its law cost and local aspect for explaining shape of plant and tree roots.

**Code free to use, please cite the author according to the license !**

The code is based on an finite difference approximation of the temperature equation solved on arbitrary domains. It uses a sparse direct solver and can converges on moderately powerfull computer within an hour. The cellular automaton algorithm part by itself is a pure fabrication of this study and has no anteriority. 

## Step 1: arbitrary starting shape
We start with an arbitrary cooling shape with gradients at the interface between cooling material (dark) and heating surface (white). The heat can flow only through a localized heat sink (blue).
![Step1](https://github.com/Raphael-Boichot/Tree-network-structure-generation-for-heat-conduction-by-cellular-automaton/blob/main/Pictures/STEP1.png)

## Step 2: Cellular automaton driven by gradients
An evolutionnary algorithm (Cellular Automaton) is used to evolve the shape by attracting conductive matter along temperature gradients. It mimicks the chemotaxis of roots in a nutrient medium that follows concentration gradients. Conductive matter evolves like a growing organism trying to maximize food extraction (heat) in a closed space (heating pad). 
![Step2](https://github.com/Raphael-Boichot/Tree-network-structure-generation-for-heat-conduction-by-cellular-automaton/blob/main/Pictures/STEP2.png)

## Step 3: convergence
The shape ceases to evolve once thermal gradients are equalized around conductive matter. The solution is not optimal as no objective function is minimized but the topology evolved is an efficient local minima and most of all: it converges very fast ! It can outperform most of the other methods based on pure mathematics to attack the problem. It is however an average performer compared to other evolutionnaty algorithms (both gradient based or global).
![Step3](https://github.com/Raphael-Boichot/Tree-network-structure-generation-for-heat-conduction-by-cellular-automaton/blob/main/Pictures/STEP3.png)

## Code output during calculation
Science must be fancy so the code outputs cool figures while converging. As the problem is mainly symmetrical, only half geometries are considered for calculations.
![output](https://github.com/Raphael-Boichot/Tree-network-structure-generation-for-heat-conduction-by-cellular-automaton/blob/main/Pictures/Code_Output.png)

## Exemple of convergence path for kp/k0= 10 and filling ratio = 0.3 (10 steps per frame)
![convergence](Pictures/CA_Output.gif)

## Epilogue and funfacts

This code and some of my following papers have more or less killed the [constructal theory](https://en.wikipedia.org/wiki/Adrian_Bejan#Constructal_law) which was very famous in the early 2000s as a "theory of everything" in engineering. As killing [bullshit theories](https://cambridgescholars.com/product/978-1-5275-3839-9) is my favorite activity, I consider the job as done as this algorithm was more or less the first nail in the coffin. The author of the now forgotten constructal theory first tried to prevent my papers to be published and then tried to claim my results to be own part of his theory, which I always reject. This particular algorithm was also attacked for plagiarism without any success and the strikers went crying as soon as I took out my lab notebook with proof of anteriority. Finally, the code principle was copied (without citing me) and patented (citing me, yes this is particularly stupid as it renders the patent immediately obsolete !) by a noticeable number of assholes publishing in countries from all around the world were respecting deontology seems to be elective. 

I had clearly imagined a more peaceful begining of scientific career but hey, plagiarism is just a form of flattery after all...
That said, enjoy the code !





