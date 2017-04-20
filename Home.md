#Proyecto Modelacion
print('todos los valores deben estar en kg, cm')
h = float(input("ingrese valor de la altura: "))
e = float(input("ingrese valor del recubrimiento: "))
b = float(input("ingrese valor de la base: "))
fc = float(input("ingrese valor f'c: "))
fy = float(input("ingrese valor fy: "))
mu = float(input("ingrese valor del momento: "))*(10**5)

fi=0.9

d=float(h)-float(e)
m=fy/(0.85*fc)
print('m es ', round(m,2))

R=mu/(fi*b*(d**2))
print('R es: ',round(R,2))

#'valor de beta que depende de fc'
if fc <= 280:
 bi=0.85
elif fc>=560:
 bi=0.65
else:
    bi=0.85-(fc-280)*(0.05/70)
print('bi ', bi)

'Cuantias minimas'

p1=14/fy 
p2=(0.8*(fc**0.5))/fy
if p1>p2:
    pmin=p1
else:
    pmin=p2

print('pmin ', pmin)

'Cuantia maxima'

cd=0.003/(0.005+0.003)
pmax=(bi*cd)/m

print('pmax ', pmax)

'cuantia de diseño'
pdi=(1/m)*(1-((1-((2*m*R)/fy))**0.5))
print('pdi ', pdi)
if pdi<pmin:
    p=pmin
elif pdi>pmax:
    print('se requiere doble refuerzo')
else:
   p=pdi

print(round(p,5))
'Area de acero requerida'
if pdi<=pmax:
    As=p*b*d
    print(round(As,2))
else:
   print('se requiere doble refuerzo')