```cpp
#include "Neuron.h"
#include <vector>


class Neural_network {
public:

    /*Наследник нейрона. Входной нейрон. Просто передает сигнал дальше.*/
    class Input_neuron : public Neuron
    {
    public:
        Input_neuron() { get_axon_ref().set_input(true); }
        //Конструктор копирования
        Input_neuron (const Input_neuron& inputNeuron);
        
        void set_value(float v) { value = v; }
        float get_value() const { return value; }

        Input_neuron& operator=(const Input_neuron& inputNeuron);
    private:
        //Входной нерон должен просто возвращать устанавленное в него значение
        float sum_function() const override {return value;
        }
        float value{};
    };

    /*Наследник входного нейрона. Bias всегда возвращает 1. Он нужен, чтобы сеть могла учится, даже тогда, когда на все входы = 0*/
    class Bias_neuron : public Input_neuron
    {
    public:
        Bias_neuron() : Input_neuron() { set_value(1);}
    };

    Neural_network();

    /*Возвращает ответ сети на вход in. Размер in == размеру входного слоая - 1*/ 
    std::vector<float> test(const std::vector<float> &in);

    //Возвращает колличество слоев. Или колличество скрытых слоев + 2;
    int size() const;
    int input_layer_size() const { return inNeurons.size(); }
    //Возвращает колличество скрытых слоев
    int hidden_layers_size() const {return hidNeurons.size(); }
    //Возвращает колличество нейронов в скрытым слоем ind_layer
    int hidden_layer_size(int ind_layer) const;
    int out_layer_size() const { return outNeurons.size(); }

    //Функции добавлния нейрона в слой
    void add_input_neuron(const Input_neuron& inputNeuron);
    void add_hidden_neuron(int ind_layer, const Neuron& neuron);
    void add_out_neuron(const Neuron& neuron);
   
    //Функции получение нейрона из нейронной сети
    Input_neuron& get_input_neuron_ref(int ind);
    Neuron& get_hid_neuron_ref(int ind_lay, int ind_n);
    Neuron& get_out_neuron_ref(int ind);

    ~Neural_network();
private:
    void set_inputs(std::vector<float> inputs);

    std::vector<Input_neuron*> inNeurons;
    std::vector<std::vector<Neuron*>> hidNeurons;
    std::vector<Neuron*> outNeurons;
};
```
