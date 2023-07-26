saldo = 2000000

print("Bienvenido  a SamSung")
print("Vamos a comprar un nuevo Celular.")

opcion = int(input(("1. Galaxy Note S\n2. Galaxy Note T\n3. Galaxy Note F\n Seleccione alguna opcion: ")))

if opcion == 1:
    print("El Dispositivo Movil seleccionado es el GALAXY NOTE S, su valor es de $800.000")
    cel = 800000
    if 800000 > saldo:
        print("Lo siento, no tienes el dinero suficiente para hacer esta comrpa.")
    else:
        opcion = input("Deseas comprar algun accesoriosorios? (si/no)\n")
    if opcion == "si":
        print("Que accesoriosorios gustarias comprar")
        accesorio = int(input("1. Cargador\n2. Audifonos\n3. Estuche\n Escoje una opcion: "))
        if accesorio == 1:
            print("Compra Exitosa")
            print("Acabas de selccionar CARGADOR, por lo que su precio es $50.000")
            buy = 50000 + cel
            print("Tu total de compra es: ", buy)
            total = saldo - buy  
            print("Dinero restante es de: ", total)
            pds = input("Quires comprar otro accesoriosorio? (si/no)\n")
            if pds == "si":
                accesorio = int(input("1. Audifonos\n2. Estuche\n Escoje una opcion: "))
                if accesorio == 1:
                    print("Compra Exitosa")
                    print("Acabas de selccionar AUDIFONOS, por lo que su precio es $150.000")
                    buy = 150000 
                    print("Tu total de compra es: ", buy)
                    total = saldo - buy
                    if total > saldo:
                        print("No puedes comprar este articulo, te has quedado sin dinero.")
                    elif total < saldo:
                        print("Compra Exitosa")
                        print("Dinero restante es de: ", total)
            elif pds == "no" or pds == "No" or pds == "NO":
                print("Gracias por la compra y por confiar en nosotros.")
        elif accesorio == 2:
            print("Compra Exitosa")
            print("Acabas de selccionar AUDIFONOS, por lo que su precio es $150.000")
            buy = 150000 + cel
            print("Tu total de compra es: ", buy)
            total = saldo - buy
            print("Dinero restante es de: ", total)
            pds = input("Quires comprar otro accesoriosorio? (si/no)\n")
            if pds == "si":
                accesorio = int(input("1. Audifonos\n2. Estuche\n Escoje una opcion: "))
                if accesorio == 1:
                    print("Compra Exitosa")
                    print("Acabas de selccionar AUDIFONOS, por lo que su precio es $150.000")
                    buy = 150000 
                    print("Tu total de compra es: ", buy)
                    total = saldo - buy
                    if total > saldo:
                        print("No puedes comprar este articulo, te has quedado sin dinero.")
                    elif total < saldo:
                        print("Compra Exitosa")
                        print("Dinero restante es de: ", total)
            elif pds == "no" or pds == "No" or pds == "NO":
                print("Gracias por la compra y por confiar en nosotros.")
        elif accesorio == 3:
            print("Compra Exitosa")
            print("Acabas de selccionar ESTUCHE, por lo que su precio es $30.000")
            buy = 30000 + cel
            print("Tu total de compra es: ", buy)
            total = saldo - buy 
            print("Dinero restante es de: ", total)
            pds = input("Quires comprar otro accesoriosorio? (si/no)\n")
            if pds == "si":
                accesorio = int(input("1. Audifonos\n2. Estuche\n Escoje una opcion: "))
                if accesorio == 1:
                    print("Compra Exitosa")
                    print("Acabas de selccionar AUDIFONOS, por lo que su precio es $150.000")
                    buy = 150000 
                    print("Tu total de compra es: ", buy)
                    total = saldo - buy
                    if total > saldo:
                        print("No puedes comprar este articulo, te has quedado sin dinero.")
                    elif total < saldo:
                        print("Compra Exitosa")
                        print("Dinero restante es de: ", total)
            elif pds == "no" or pds == "No" or pds == "NO":
                print("Gracias por la compra y por confiar en nosotros.")
        else:
            print("Opcion invalida.")
    elif opcion == "no" or opcion == "No":
        print("El precio total de comra es de: $800.000",)
elif opcion == 2:
    print("El Dispositivo Movil seleccionado es el GALAXY NOTE T, su valor es de $1.800.000")
    cel = 1800000
    if 1800000 > saldo:
        print("Lo siento, no tienes el dinero suficiente para hacer esta comrpa.")
    else:
       opcion = input("Deseas comprar algun accesoriosorios? (si/no)\n")
    if opcion == "si":
        print("Que accesoriosorios gustarias comprar: ")
        accesorio = int(input("1. Cargador\n2. Audifonos\n3. Estuche\n Escoje una opcion: "))
        if accesorio == 1:
            print("Compra Exitosa")
            print("Acabas de selccionar CARGADOR, por lo que su precio es $50.000")
            buy = 50000 + cel
            print("Tu total de compra es: ", buy)
            total = saldo - buy 
            print("Dinero restante es de: ", total)
            pds = input("Quires comprar otro accesoriosorio? (si/no)\n")
            if pds == "si":
                accesorio = int(input("1. Audifonos\n2. Estuche\n Escoje una opcion: "))
                if accesorio == 1:
                    print("Compra Exitosa")
                    print("Acabas de selccionar AUDIFONOS, por lo que su precio es $150.000")
                    buy = 150000 
                    print("Tu total de compra es: ", buy)
                    total = saldo - buy
                    if total > saldo:
                        print("No puedes comprar este articulo, te has quedado sin dinero.")
                    elif total < saldo:
                        print("Compra Exitosa")
                        print("Dinero restante es de: ", total)
            elif pds == "no" or pds == "No" or pds == "NO":
                print("Gracias por la compra y por confiar en nosotros.")
        elif accesorio == 2:
            print("Compra Exitosa")
            print("Acabas de selccionar AUDIFONOS, por lo que su precio es $150.000")
            buy = 150000 + cel
            print("Tu total de compra es: ", buy)
            total = saldo - buy 
            print("Dinero restante es de: ", total)
            pds = input("Quires comprar otro accesoriosorio? (si/no)\n")
            if pds == "si":
                accesorio = int(input("1. Audifonos\n2. Estuche\n Escoje una opcion: "))
                if accesorio == 1:
                    print("Compra Exitosa")
                    print("Acabas de selccionar AUDIFONOS, por lo que su precio es $150.000")
                    buy = 150000 
                    print("Tu total de compra es: ", buy)
                    total = saldo - buy
                    if total > saldo:
                        print("No puedes comprar este articulo, te has quedado sin dinero.")
                    elif total < saldo:
                        print("Compra Exitosa")
                        print("Dinero restante es de: ", total)
            elif pds == "no" or pds == "No" or pds == "NO":
                print("Gracias por la compra y por confiar en nosotros.")
        elif accesorio == 3:
            print("Compra Exitosa")
            print("Acabas de selccionar ESTUCHE, por lo que su precio es $30.000")
            buy = 30000 + cel
            print("Tu total de compra es: ", buy)
            total = saldo - buy
            print("Dinero restante es de: ", total)
            pds = input("Quires comprar otro accesoriosorio? (si/no)\n")
            if pds == "si":
                accesorio = int(input("1. Audifonos\n2. Estuche\n Escoje una opcion: "))
                if accesorio == 1:
                    print("Compra Exitosa")
                    print("Acabas de selccionar AUDIFONOS, por lo que su precio es $150.000")
                    buy = 150000 
                    print("Tu total de compra es: ", buy)
                    total = saldo - buy
                    if total > saldo:
                        print("No puedes comprar este articulo, te has quedado sin dinero.")
                    elif total < saldo:
                        print("Compra Exitosa")
                        print("Dinero restante es de: ", total)
            elif pds == "no" or pds == "No" or pds == "NO":
                print("Gracias por la compra y por confiar en nosotros.")
        else:
            print("Opcion invalida.")
    elif opcion == "no" or opcion == "No":
        print("El precio total de su compra es: $1.800.000")
elif opcion == 3:
    print("El Dispositivo Movil seleccionado es el GALAXY NOTE F, su valor es de $2.800.000")
    cel = 2800000
    if 2800000 > saldo:
        print("Lo siento, no tienes el dinero suficiente para hacer esta comrpa.")
    else:
        opcion = input("Deseas comprar algun accesoriosorios? (si/no)\n")
    if opcion == "si":
        print("Que accesoriosorios gustarias comprar: ")
        accesorio = int(input("1. Cargador\n2. Audifonos\n3. Estuche\n Escoje una opcion: "))
        if accesorio == 1:
            print("Compra Exitosa")
            print("Acabas de selccionar CARGADOR, por lo que su precio es $50.000")
            buy = 50000 + cel
            print("Tu total de compra es: ", buy)
            total = saldo - buy 
            print("Dinero restante es de: ", total)
            pds = input("Quires comprar otro accesoriosorio? (si/no)\n")
            if pds == "si":
                accesorio = int(input("1. Audifonos\n2. Estuche\n Escoje una opcion: "))
                if accesorio == 1:
                    print("Compra Exitosa")
                    print("Acabas de selccionar AUDIFONOS, por lo que su precio es $150.000")
                    buy = 150000 
                    print("Tu total de compra es: ", buy)
                    total = saldo - buy
                    if total > saldo:
                        print("No puedes comprar este articulo, te has quedado sin dinero.")
                    elif total < saldo:
                        print("Compra Exitosa")
                        print("Dinero restante es de: ", total)
            elif pds == "no" or pds == "No" or pds == "NO":
                print("Gracias por la compra y por confiar en nosotros.")
        elif accesorio == 2:
            print("Compra Exitosa")
            print("Acabas de selccionar AUDIFONOS, por lo que su precio es $150.000")
            buy = 150000 + cel
            print("Tu total de compra es: ", buy)
            total = saldo - buy 
            print("Dinero restante es de: ", total)
            pds = input("Quires comprar otro accesoriosorio? (si/no)\n")
            if pds == "si":
                accesorio = int(input("1. Audifonos\n2. Estuche\n Escoje una opcion: "))
                if accesorio == 1:
                    print("Compra Exitosa")
                    print("Acabas de selccionar AUDIFONOS, por lo que su precio es $150.000")
                    buy = 150000 
                    print("Tu total de compra es: ", buy)
                    total = saldo - buy
                    if total > saldo:
                        print("No puedes comprar este articulo, te has quedado sin dinero.")
                    elif total < saldo:
                        print("Compra Exitosa")
                        print("Dinero restante es de: ", total)
            elif pds == "no" or pds == "No" or pds == "NO":
                print("Gracias por la compra y por confiar en nosotros.")
        elif accesorio == 3:
            print("Compra Exitosa")
            print("Acabas de selccionar ESTUCHE, por lo que su precio es $30.000")
            buy = 30000 + cel
            print("Tu total de compra es: ", buy)
            total = saldo - buy 
            print("Dinero restante es de: ", total)
            pds = input("Quires comprar otro accesoriosorio? (si/no)\n")
            if pds == "si":
                accesorio = int(input("1. Audifonos\n2. Estuche\n Escoje una opcion: "))
                if accesorio == 1:
                    print("Compra Exitosa")
                    print("Acabas de selccionar AUDIFONOS, por lo que su precio es $150.000")
                    buy = 150000 
                    print("Tu total de compra es: ", buy)
                    total = saldo - buy
                    if total > saldo:
                        print("No puedes comprar este articulo, te has quedado sin dinero.")
                    elif total < saldo:
                        print("Compra Exitosa")
                        print("Dinero restante es de: ", total)
            elif pds == "no" or pds == "No" or pds == "NO":
                print("Gracias por la compra y por confiar en nosotros.")
        else:
            print("Opcion invalida.")
    elif opcion == "no" or opcion == "No":
        print("El precio total de su compra es de: $2.800.000")