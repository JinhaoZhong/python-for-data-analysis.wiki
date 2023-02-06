# class  
eg: class circle(radius, color):  
      def __init__(self,radius,color):  
          self.radius=radius;  
          self.color=color;  
      def addradius(self, r):
            self.radius=self.radius+r
            return(self.radius)

create obj: redcir=circle(6,red)  
redcir.radius=1  ##then radius=1

# read/open file
open file:  
with open("C:/Users/ZJH_8/Desktop/tmp.txt","r") as f1:  
    file=f1.read()  
print(f1.closed)  
print(file)  

Exception Handling  
