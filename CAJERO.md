contraseña = 123456
saldo = 100000
credito = 300000
cuenta = 29812

def Cambio_password():
    contrasena_nueva = int(input("Ingrese contraseña nueva: "))
    print("Contraseña cambiada con exito.")
        
def contraseñaFn ():
    contraseña = int(input("Ingrese la contraseña: "))
    intentos = 1

    while contraseña != contraseña:
        if intentos == 3:
            print("Clave bloqueada")
        else:
            print("Contraseña correcta. Intento", intentos , "de 3")
            contraseña = int(input("Ingrese la contraseña: "))
            intentos += 1
def welcome ():
    print("Bienvenido a BanColombia")
    opciones = int(input("Escoja una opcion:\n1. Retiro de Tarjeta de debito\n2. Avance de Tarjeta de credito,\n3. Consignar \n4. Pago \n5. Conusltar la Tarjeta Debito \n6. Conusltar la Tarjeta Credito\n7. Cambiar contraseña\n Escoje una opcion: "))
    if opciones == 1:
        DebitoFn ()
    elif opciones == 2:  
        CreditoFn ()
    elif opciones == 3:
        ConsignarFn ()
    elif opciones == 4:
        DepositarFn ()
    elif opciones == 5:
        TDebitoFn ()
    elif opciones == 6:
        TCreditoFn ()
    elif opciones == 7:
        Cambio_password ()
    else:
        print("Opcion invalida.")

     
def DebitoFn ():

    opciones = int(input("Valor a retirar:  \n1. 20000\n2. 50000\n3. 100000\n4. 200000\n5. 600000\n6. 12000000\n7. Otra opcion\n Elige una opcion:"))
    contraseñaFn ()

    if opciones == 1:
        valor_retiro = 20000
    elif opciones == 2:
        valor_retiro = 50000
    elif opciones == 3:
        valor_retiro = 100000
    elif opciones == 4:
        valor_retiro = 200000
    elif opciones == 5:
        valor_retiro = 600000
    elif opciones == 6:
        valor_retiro = 12000000
    elif opciones == 7:
        valor_retiro = int(input("Ingrese otro valor a retirar: "))
    else:
        print("Opciones invalida")
        return

    if valor_retiro > saldo:
            print("Lo siento, no puedes retirar esta cantidad de dinero.")
    else:
        print("Retiro, exitoso")
        print("Su saldo actual es: ", saldo - valor_retiro)

def CreditoFn ():
    opciones = int(input("Valor a retirar:  \n1. 20000\n2. 50000\n3. 100000\n4. 200000\n5. 600000\n6. 12000000\n7. Otra opcion\n Elige una opcion:"))
   
    if opciones == 1:
        valor_retiro = 20000
    elif opciones == 2:
        valor_retiro = 50000
    elif opciones == 3:
        valor_retiro = 100000
    elif opciones == 4:
        valor_retiro = 200000
    elif opciones == 5:
        valor_retiro = 600000
    elif opciones == 6:
        valor_retiro = 12000000
    elif opciones == 7:
        valor_retiro = int(input("Ingrese otro valor a retirar: "))
    else:
        print("Opciones invalida")
        return

    if valor_retiro > saldo:
            print("Lo siento, no puedes retirar esta cantidad de dinero.")
    else:
        print("Retiro, exitoso")
        print("Su saldo actual es: ", credito - valor_retiro)


def ConsignarFn ():
    n_cuenta = int(input("Ingrese el numero de cuenta: "))

    if n_cuenta == cuenta:
        consig = int(input("Ingrese la cantidad de dinero que vas a consignar: "))
        cosi = consig =+ saldo
    else:
        print("Numero de cuenta incorrecta.")

def DepositarFn ():
    n_cuenta = int(input("Ingrese su numero de cuanta: "))
    depos = int(input("Ingrese la cantidad de dinero que vas a depositar: "))
    depo = depos =+ saldo


def TDebitoFn ():
    print(f"El saldo actual de su Tarjeta Debito es: {saldo}")

def TCreditoFn ():
    print(f"El saldo actual de su Tarjeta Credito es: {credito}")

welcome ()
