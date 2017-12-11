Welcome to the hyperoperation wiki!

# Purpose

The purpose of this project is to define a "sub addition" operation, defined by symbol 'µ'.

For exemple, let's use S=4+3=7.

Then, we can write using µ : S=3µ3µ3µ3

So we can define µ in general : xµy=yµy...µy (repeating 'x' times)

# Table computation

We can try to compute a table (as for addition or multiplication) from 0 to 9.

We know from definition that xµx=2+x, so we can create diagonal line :

**µ	00	01	02	03	04	05	06	07	08	09**

**00**	02									

**01**	..	03								

**02**	..	..	04							

**03**	..	..	..	05						

**04**	..	..	..	..	06					

**05**	..	..	..	..	..	07				

**06**	..	..	..	..	..	..	08			

**07**	..	..	..	..	..	..	..	09		

**08**	..	..	..	..	..	..	..	..	10	

**09**	..	..	..	..	..	..	..	..	..	11

Still using definition and recurence from xµx=2+x, we can compute :

(2+x)µx = xµxµx = 3+x

(3+x)µx = xµxµxµx = 4+x

...

(y+x)µx = (y+1)+x

So we can complete table, exept for cells just next to diagonal line :

**µ	00	01	02	03	04	05	06	07	08	9**

**00**	02	..	03	04	05	06	07	08	09	10

**01**	..	03	..	04	05	06	07	08	09	10

**02**	03	..	04	..	05	06	07	08	09	10

**03**	04	04	..	05	..	06	07	08	09	10

**04**	05	05	05	..	06	..	07	08	09	10

**05**	06	06	06	06	..	07	..	08	09	10

**06**	07	07	07	07	07	..	08	..	09	10

**07**	08	08	08	08	08	08	..	09	..	10

**08**	09	09	09	09	09	09	09	..	10	..

**09**	10	10	10	10	10	10	10	10	..	11

Now we use (y+x)µx = (y+1)+x and set y=-1.

Then, we have (x-1)µx = x

So we can complete the table :

**µ	00	01	02	03	04	05	06	07	08	9**

**00**	02	01	03	04	05	06	07	08	09	10

**01**	01	03	02	04	05	06	07	08	09	10

**02**	03	02	04	03	05	06	07	08	09	10

**03**	04	04	03	05	04	06	07	08	09	10

**04**	05	05	05	04	06	05	07	08	09	10

**05**	06	06	06	06	05	07	06	08	09	10

**06**	07	07	07	07	07	06	08	07	09	10

**07**	08	08	08	08	08	08	07	09	08	10

**08**	09	09	09	09	09	09	09	08	10	09

**09**	10	10	10	10	10	10	10	10	09	11

# First properties and limitations

Regarding table construction, we can define some properties.

Define a general formula for 'µ' operation:
* x µ x = 2+x
* (x-1) µ x = x
* x µ y = max(x;y)+1 (if |x-y|>=2)

Array is symetric to diagonal line, so operation is commutative x µ y = y µ x

There is no neutral contant element e such as : x µ e = e µ x = x. So, there is also no reverse element

"sub addition" operation computation is defined using "addition" operation.
This is not the best we can expect, but addition is the most primitive operation we usually define.

Have a unexpected behaviour comparing to addition.

For addition, we have :

3*a = a+a+a

2*a = a+a

1*a = a

0*a = a

But for sub addition, we have :

3+a = aµaµa

2+a = aµa

1+a = aµ(a-1)

0+a = has to be computed

# Other properties

General algebra properties are :
* power associative : x[x(xx)] = [x(xx])x = (xx)(xx) = xxxx
* flexible : (xy)x = x(yx) = xyx
* commutative : xy = yx
* alternative :
* * left  (xx)y = x(xy) 
* * right y(xx) = (yx)x
* moufang
* * 0. z(x(zy)) = ((zx)z)y;
* * 1. x(z(yz)) = ((xz)y)z
* * 2. (zx)(yz) = (z(xy))z = z((xy)z).
* bol loop :
* * left  x(y(xz)) = (x(yx))z <-> Z(X(ZY)) = (Z(XZ))Y <-> z(x(zy)) = (z(xz))y
* * right ((zx)y)x = z((xy)x)
* associative : (xy)z = x(yz) = xyz
* bruck loops : (ab)−1 = a−1 b−1

And they are related by tree :

____________commutative -> flexible

associative -> alternative -> flexible -> power associative

____________________________+> moufang <-> bol

As we no "sub operation" is commutative, so it is also flexible and power associative.

However, it does not respect those properties
* alternativity
* * left : (0µ0)µ3=2µ3=3 vs. 0µ(0µ3)=0µ4=5
* * right : 3µ(0µ0)=3µ2=3 vs. (3µ0)µ3=4µ0=5
* bol
* * left : 0µ(0µ(0µ1))=0µ(0µ1)=0µ1=1 vs. (0µ(0µ0))µ1=(0µ2)µ1=3µ1=4
* * right : ((1µ0)µ0)µ0=(1µ0)µ0=1µ0=1 vs. 0µ((0µ0)µ1)=0µ(2µ1)=0µ2=3
So it is not alternative nor associative 
# Equation solving
Even if there is no opsite element defined, we can solve equation : aµx=b,with a et b as known vavlus, x as unknown and b>=a
* if b==2+a : x=a
* else if b==a+1 : x=b ou x<=a-2
* else if b== a : x= a-1
* else : x=b-1

# main TODO

* negative values
* decimal values
* define recursive sub-sub-...-addition
* implement over exponentiation
