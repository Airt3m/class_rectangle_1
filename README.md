#include <iostream>

using namespace std;

class Rectangle {
    private:
        double width;
        double height;
        double size;
        
    public:
        Rectangle(){
            width = 1;
            height = 1;
        }
        
        Rectangle(double s){
            size = s;
        }

        Rectangle(double w, double h){
            width = w;
            height = h;
        }
        
        void print(){
            if (width == height){
                cout << "Квадрат " << width << "x" << height << " (Площадь: " << width * height << ", " << "периметр: " << 2 * (width + height) << ")" << endl;
            }
            if (width != height){
                cout << "Прямоугольник " << width << "x" << height << "(Площадь: " << width * height << ", " << "периметр: " << 2 * (width + height) << ")" << endl;
            }
            /*if (size != 0){
                cout << "Квадрат " << size << "x" << size << " (Площадь: " << size * size << ", " << "периметр: " << 4 * size << ")" << endl;
            }*/

        }

        void print1(){
            if (size != 0){
                cout << "Квадрат " << size << "x" << size << " (Площадь: " << size * size << ", " << "периметр: " << 4 * size << ")" << endl;
            }
        }
        
        
        void scale(double factor){
            if (factor > 0){
                width = width * factor;
                height = height * factor;
                size = size * factor;
            } 
            else{
                cout << "Ошибка: ширина и высота должны быть > 0" << endl;
            }
        }


        /*double area2(){ 
            return size * size; 
        }

        double perimeter2(){ 
        return 4 * size; 
        }

        bool is_square2(){ 
        return 1; 
        }

        double area(){ 
            return width * height; 
        }
    
        double perimeter(){ 
        return 2 * (width + height); 
        }
    
        bool is_square(){ 
        return width == height; 
        }*/
};

int main() {

Rectangle rec;
Rectangle square(3);
Rectangle rect1(5, 4);
Rectangle rect2(7, 3);
Rectangle rect3(8,11);
rec.scale(5);
rect1.scale(2);
square.scale(3);
rect1.print();
rec.print();
square.print1();

/*cout << rec.area() << endl;
cout << rec.perimeter() << endl;
cout << rec.is_square() << endl;

cout << square.area2() << endl;
cout << square.perimeter2() << endl;
cout << square.is_square2() << endl;

cout << "Площадь прямоуг: " << rect.area() << endl;
cout << "Периметр прямоуг: " << rect.perimeter() << endl;
cout << "Квадрат ли прямоуг? " << rect.is_square() << endl;*/



}
