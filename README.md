# Bartas.samoska
#Part 1

class Item:
    # Creating a item with name and age
    def __init__(self, name, age):
        self.name = name
        self.age = age

class Smartshelf:
    # Creating Smartshelf class which stores non-null item objects and gives information related to them
    def __init__(self):
        self.items = []

   def add(self, item):
    # If the item not none than add it to the shelf
        if item is not None:
            self.items.append(item)

  def number_of_items(self):
    # Gives the number of the items that are currently stored in the shelf
        return len(self.items)

def main():
    # Creating a Smartshelf instance
    shelf = Smartshelf()
    
    
   shelf.add(Item("Clock", 400))
    shelf.add(Item("Newspaper", 20))
    print(shelf.number_of_items()) 

   shelf.add(Item("Pen", 35))
    print(shelf.number_of_items())  

    # Adding None (Null item)
   shelf.add(None)
    print(shelf.number_of_items()) 


if __name__ == "__main__":
    main()


#Part 2

import math
from abc import ABC, abstractmethod
from functools import total_ordering

# Interface: Scalable 
class Scalable:
    
    # Abstract method
   def scale(self, factor: float):
        pass

# Interface: Rotatable 
class Rotatable:
    
    # Abstract method
   def rotate(self):
        pass

# Abstract Base Class: GeometricObject
class GeometricObject(ABC, Scalable):

    # Abstract method
   def get_area(self) -> float:
        pass

    # Abstract method
   def get_perimeter(self) -> float:
        pass

   def __lt__(self, other):
        if not isinstance(other, GeometricObject):
            return NotImplemented
        return self.get_area() < other.get_area()

   def __eq__(self, other):
        if not isinstance(other, GeometricObject):
            return NotImplemented
        return self.get_area() == other.get_area()

# Class: Circle
class Circle(GeometricObject):

   def __init__(self, radius: float):
        self._radius = radius if radius > 0 else 0

   def get_radius(self) -> float:
        return self._radius

   def set_radius(self, r: float):
        if r > 0:
            self._radius = r

   def get_diameter(self) -> float:
        return 2 * self._radius

   def get_area(self) -> float:
        return math.pi * self._radius ** 2

   def get_perimeter(self) -> float:
        return 2 * math.pi * self._radius

   def scale(self, factor: float):
        if factor > 0:
            self._radius *= factor

# Class: Rectangle
class Rectangle(GeometricObject, Rotatable):

   def __init__(self, width: float, height: float):
        self._width = width if width > 0 else 0
        self._height = height if height > 0 else 0

   def get_width(self) -> float:
        return self._width

   def get_height(self) -> float:
        return self._height

   def set_width(self, w: float):
        if w > 0:
            self._width = w

   def set_height(self, h: float):
        if h > 0:
            self._height = h

   def get_area(self) -> float:
        return self._width * self._height

   def get_perimeter(self) -> float:
        return 2 * (self._width + self._height)

   def scale(self, factor: float):
        if factor > 0:
            self._width *= factor
            self._height *= factor

   def rotate(self):
        self._width, self._height = self._height, self._width

def main():
    c1 = Circle(3)
    r1 = Rectangle(4, 6)

   print("Circle area:", round(c1.get_area(), 2))
   print("Rectangle area:", r1.get_area())

    # Scale both
   c1.scale(2)
   r1.scale(0.5)

   print("Scaled Circle radius:", c1.get_radius())
   print("Scaled Rectangle (w, h):", r1.get_width(), r1.get_height())

    # Rotate rectangle
   r1.rotate()
   print("Rotated Rectangle (w, h):", r1.get_width(), r1.get_height())

    # Comparison
   c2 = Circle(5)
   print("Is Circle(3) < Circle(5)?", c1 < c2)

if __name__ == "__main__":
    main()
