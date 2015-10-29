Welcome to the Phylogenetic-distances-MYSQL- wiki!

Comparación de eck Escherichia coli 55989 (EAEC) contra otras especies:

select dist_org_b, dist_value from phylo_dist where dist_org_a="eck" and dist_value like "%0.00%";

Escherichias
ebd coli
ebr coli 	0.0016
ebw coli
ecc coli
ecd coli
ece coli 	0.0016
ecf coli
ecg coli 	0.0018
eci coli 	0.0017
ecj coli
eck coli
ecl coli
ecm coli 	0.0016
eco coli
ecp coli 	0.0016
ecq coli
ecr coli
ecs coli
ect coli
ecv coli 	0.0018
ecw coli
ecx coli
ecy coli
ecz coli 	0.0017
efe fergusonii 	0.0028
eoh coli
eoi coli
eoj coli
eok coli
etw coli
eum coli

Shigellas
sbc 		0.0015
sbo 		0.0025
sdy 		0.0026
sfl 		0.0031
sfv 		0.0018
sfx		0.0014
ssn 		0.0033

select dist_org_b, dist_value from phylo_dist where dist_org_a="eck" and dist_value like "%0.01%";

Salmonellas y Citrobacter koseri ATCC BAA-895 (cko)
cko		0.0193
sea enterica	0.0192
sed enterica	0.0188
see enterica	0.0193
seg enterica	0.0196
seh enterica	0.0189
sei enterica	0.0198
set enterica	0.0191
sew enterica	0.0199
spq enterica	0.0195
stm enterica	0.0188
stt enterica	0.0198
sty enterica	0.0199

select dist_org_b, dist_value from phylo_dist where dist_org_a="eck" and dist_value like "%0.02%";

Salmonellas y Citrobacter rodentium ICC168 (cro)
cro		0.0217
sec enterica	0.0212
sek enterica	0.0203
ses enterica	0.0207
spt enterica	0.0200

select dist_org_b, dist_value from phylo_dist where dist_org_a="eck" and dist_value like "%0.03%";
select dist_org_b, dist_value from phylo_dist where dist_org_a="eck" and dist_value like "%0.04%”;

Cronobacter turicensis z3032 (ctu), Enterobacter y Klebsiella
ctu		0.0381
enc enterobacter0.0327
esa enterobacter0.0381
esc enterobacter0.0303
ent enterobacter0.0453
kpe klebsiella	0.0346
kpn klebsiella	0.0315
kpu klebsiella	0.0312
kva klebsiella	0.0336

Escherichias, Shigellas, Salmonellas, Citrobacter, Cronobacter, Enterobacter y Klebsiella. Tienen una distancia filogenética menor a 0.05