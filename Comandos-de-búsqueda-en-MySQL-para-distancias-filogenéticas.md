Existen varias tablas que relacionan la distancia filogenética en la base de datos Merinos:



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

Escherichias, Shigellas, Salmonellas, Citrobacter, Cronobacter, Enterobacter y Klebsiella. Tienen una distancia filogenética menor a 0.05


