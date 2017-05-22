`# Tesis Doctoral - UPV/EHU
# Cálculo de la significancia de r mediante el estadístico-t y la funcion cor.test()

# generamos los vectores Nivel de confianza y Nota para CVA-1
# nivelC <- c(0.79,0.40,0.60,0.80,0.51,0.90,0.75,0.55,0.65,0.60,0.40,0.40,0.35,0.80,0.25,0.60,0.60,0.60,0.40,0.40,0.75,0.60,0.51)
# nota <- c(9.58,8,7,9,6,9.75,9,9,9,9,8,7,8,9,7,8,8,8.5,7,6.5,9,9,9)

# generamos los vectores Nivel de confianza y Nota para CVA-2
# nivelC <- c(0.51,0.90,0.75,0.55,0.65,0.60,0.80)
# nota <- c(7,9,8,8,8,9,10)

# generamos los vectores Nivel de confianza y Nota para CVA-3
# nivelC <- c(0.51,0.90,0.75,0.55,0.65,0.60,0.40,0.40,0.35,0.80,0.25,0.60,0.60,0.60,0.40,0.40)
# nota <- c(7,9,9,7,8,9,6,7,8,9.5,5,9,8,9.5,7,8)

# generamos los vectores Nivel de confianza y Nota para CVA-4
nivelC <- c(0.35,0.80,0.25,0.60,0.60,0.60,0.40,0.40,0.75,0.60,0.51,0.51,0.90,0.75,0.55,0.65,0.60,0.40,0.40,0.35,0.80,0.25)
nota <- c(5,8,6,8,9,9,7,7,9.6,9.75,8.57,8.25,10,10,8,9,9,7,8,8,9.75,6)

# colocamos el número de la muestra 

# CVA-1
# n <- 23

# CVA-2
# n <- 7

# CVA-3
# n <- 16

# CVA-4
n <- 22

# Cálculo manual de la significancia de r

# Cálculo de r
r <- cor(nivelC,nota)

# Cálculo del estadístico-t
tr <- r*(sqrt((n-2)))/sqrt((1-r**2))
cat("valor del estadístico-t: ", tr)

# Cálculo de la p del estadístico
ptr <- 2*pt(tr, n-2, lower.tail = FALSE)
cat("valor de la p para el estadístico-t: ", ptr)

# Cálculo automático con la función de R cor.test()
# generamos los vectores Nivel de confianza y Nota para CVA-2
#nivelC <- c(0.51,0.90,0.75,0.55,0.65,0.60,0.80)
#nota <- c(7,9,8,8,8,9,10)
(cor.test(nivelC, nota))`