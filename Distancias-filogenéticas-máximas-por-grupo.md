####Distancias Filogenéticas y grupos de organismos monofiléticos

"No existe una distancia filogénetica máxima única que integre a los organismos en grupos monofiléticos. Por tanto, las distancias filogenéticas que integran grupos monofiléticos deben de ser asignadas para cada grupo."

Las distancias filogenéticas pueden integrar grupos de organismos de una misma especie o de especies cercanas (organismos que tengan 'considerablemente' poca variación con especies hermanas, en particular que tengan poca o ninguna variación en los elementos de regulación del riboswitch -confirmar que no hay variación en el riboswitch-) estos grupos se pueden reconocer como **grupos monofiléticos**

Podemos especular (debe de ser confirmado) que los organismos en grupos monofileticos presentaran una firma igual o muy similar en cada uno de sus riboswitches y que la organización de los genes a los que esté asociado también debe ser la misma o con pocas diferencias.

Sin embargo, las distancias filogenéticas que integran grupos monofiléticos son diferentes en cada filo mayor (Firmicutes, Proteobacterias, Actinobacterias, cyanobacterias . . .), por lo que se debe de asignar el máximo de distancia filogenética que integra a un grupo monofilogenético de forma independiente.
 
'filo_dist' (evaluación de distancia filogenética asignado en la base de datos de Merinos) se puede utilizar para integrar o separar a los organismos en grupos monofilético.

Ejemplos:

1.- En Firmicutes, los Lactobacillus y Pediococcus forman un grupo monofilético que se integra en distancias filogenéticas menores a 0.2697:

Lactobacillus helveticus, Lactobacillus acidophilus, Lactobacillus delbrueckii, Lactobacillus jhonsonii, Lactobacillus plantarum, Lactobacillus reuti, Lactobacillus fermentum, Lactobacillus casei, Lactobacillus sakei, Lactobacillius crispatus, Lactobacillus amylovorus, Lactobacillus salvarius, Lactobacillus rhamnosus, Lactobacillus brevis, Lactobacillus gasseri y Pediococcus pentosaceus.

2.- En Proteobacterias, gammaproteobacterias, varias especies cercanas a Escherichia forman un grupo monofilético que se integra en distancias filogenéticas menores a 0.1131:

Escherichia coli, Escherichia Fergusonii, Shigella flexneri, Shigella boydii, Shigella flexneri, Shigella boydii, Shigella sonnei, Shigella dysenteriae, Salmonella enterica, Citrobacter koseri, Citrobacter rodentium, Klebsiella pneumoniae, Klebsiella variicola, Enterobacter sp., Enterobacter clocae, Enterobacter sakazakii, Dickeya dadantii, Dickeya zeae, Cronobacter turicensis, Edwardsiella ictaluri, Edwardsiella tarda, Serratia proteamaculans, Pectobacterium atrosepticum, Pectobacterium wasabiae, Pectobacterium carotovorum, Yersinia pseudotuberculosis, Yersinia pestis, Yersinia enterocolitica, Photorhabdus luminescens, Photorhabdus asymbiotica, Erwinia billingiae, Erwinia pyrifoliae, Erwinia amylovor, Erwinia tasmaniensis, Sodalis glossinidius.

______________________________________________________________________________________

**Ejemplo de la búsqueda de distancias filogenéticas:**

Comparación de **eck** Escherichia coli 55989 (EAEC) contra otras especies:

MySQL query:
select dist_org_b, dist_value from phylo_dist where dist_org_a="eck" and dist_value like "%0.00%";

Escherichias coli:
ebd (0.00),
ebr (0.0016),
ebw (0.00),
ecc (0.00),
ecd (0.00),
ece (0.0016)
ecf (0.00),
ecg (0.0018),
eci (0.0017),
ecj (0.00),
eck (0.00),
ecl (0.00),
ecm (0.0016),
eco (0.00),
ecp (0.0016),
ecq (0.00),
ecr (0.00),
ecs (0.00),
ect (0.00),
ecv (0.0018),
ecw (0.00),
ecx (0.00),
ecy (0.00),
ecz (0.0017),
efe Escherichia fergusonii (0.0028),
eoh (0.00),
eoi (0.00),
eoj (0.00),
eok (0.00),
etw (0.00),
eum (0.00).

Shigellas:
sbc (0.0015),
sbo (0.0025),
sdy (0.0026),
sfl (0.0031),
sfv (0.0018),
sfx (0.0014),
ssn (0.0033).

MySQL query:
select dist_org_b, dist_value from phylo_dist where dist_org_a="eck" and dist_value like "%0.01%";

Salmonellas y Citrobacter koseri ATCC BAA-895 (cko):
cko Citrobacter koseri (0.0193),
sea enterica	(0.0192),
sed enterica	(0.0188),
see enterica	(0.0193),
seg enterica	(0.0196),
seh enterica	(0.0189),
sei enterica	(0.0198),
set enterica	(0.0191),
sew enterica	(0.0199),
spq enterica	(0.0195),
stm enterica	(0.0188),
stt enterica	(0.0198),
sty enterica	(0.0199).

MySQL query:
select dist_org_b, dist_value from phylo_dist where dist_org_a="eck" and dist_value like "%0.02%";

Salmonellas y Citrobacter rodentium ICC168 (cro):
cro Citrobacter rodentium (0.0217),
sec enterica	(0.0212),
sek enterica	(0.0203),
ses enterica	(0.0207),
spt enterica	(0.0200).

MySQL query:
select dist_org_b, dist_value from phylo_dist where dist_org_a="eck" and dist_value like "%0.03%";

select dist_org_b, dist_value from phylo_dist where dist_org_a="eck" and dist_value like "%0.04%”;

Cronobacter turicensis z3032 (ctu), Enterobacter y Klebsiella:
ctu Cronobacter turicensis (0.0381),
enc enterobacter (0.0327),
esa enterobacter (0.0381),
esc enterobacter (0.0303),
ent enterobacter (0.0453),
kpe klebsiella	(0.0346),
kpn klebsiella	(0.0315),
kpu klebsiella	(0.0312),
kva klebsiella	(0.0336).

Escherichias, Shigellas, Salmonellas, Citrobacter, Cronobacter, Enterobacter y Klebsiella. Tienen una distancia filogenética menor a 0.05 ...