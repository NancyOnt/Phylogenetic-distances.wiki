Existen varias tablas que relacionan a todos los organismos mediante distancias filogenéticas en la base de datos Merinos:

**phylo_dist**

contiene: dist_org_a, dist_org_b, dist_value

mysql> select dist_org_a, dist_org_b, dist_value from phylo_dist where dist_org_a="eco" and dist_org_b="bli";

eco        | bli        |     0.7727

**phylo_dist_compuesta**

contiene: dist_org_a, filo_a, dist_org_b, filo_b, dist_value

mysql> select dist_org_a, filo_a, dist_org_b, filo_b, dist_value from phylo_dist_compuesta where dist_org_a="eco" and dist_org_b="bli";

| eco        | prokaryotes,bacteria,proteobacteria | bli        | prokaryotes,bacteria,firmicutes |     0.6567 |

**phylo_dist_ori**

contiene: dist_org_a, dist_org_b, dist_value

mysql> select dist_org_a, dist_org_b, dist_value from phylo_dist_ori where dist_org_a="eco" and dist_org_b="bli";

| eco        | bli        |     0.2812 |

*NOTA: No se a que hacen referencia los valores de phylo_dist_ori y cual es la diferencia con phylo_dist. (esta tabla es información nueva, no descrita en la WEB)




