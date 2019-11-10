```cpp
#include "Neuron.h"
#include <cmath>
#include <stdexcept>

using namespace std;

/*Возвращает сигнал нейрона, обработанный функцие активации. Функция активации Сигмоида. Если аксон принадлежит входному нейрону то он просто возвращает значение нейрона*/
float Neuron::Axon::getSignal() const
{
    if (!input)
        return 1 / (1 + exp(-ownerNeuron->sum_function()));
    else
        return ownerNeuron->sum_function();
}

/*Конструтор по умолчанию. Устанавилвает аксону нейрон-владелец*/
Neuron::Neuron() : axon()
{
    axon.ownerNeuron = this;
    dendrite.clear();
}

/* Складывает значение полученное дедритом умноженное на его вес. Дендрит получает это значнеи от аксона. А аксон от совего нейрона. Так Запрашивая значения из выходных нейронов, активируется вся сеть*/
float Neuron::sum_function() const
{
    float result(0.);
    for(Dendrite d : dendrite){
        result += d.inputAkson->getSignal() * d.weight;
    }
    return result;
}

/*Конструктор, который инициализирует дендриты.*/
Neuron::Neuron(const vector<Dendrite>& dendrites) : Neuron()
{
    for(Dendrite den : dendrites)
        dendrite.emplace_back(den);
}
/*Конструктор копирования*/
Neuron::Neuron(const Neuron &neuron) : dendrite{neuron.dendrite}{
    axon.ownerNeuron = this;
    axon.set_input(neuron.axon.get_input());
}
/*Оператор копирования*/
Neuron &Neuron::operator=(const Neuron &neuron) {
    if (&neuron == this)
        return *this;

    axon.ownerNeuron = neuron.axon.ownerNeuron;
    axon.set_input(neuron.axon.get_input());
    return *this;
}
/*Возвращает ссылку на дедрит*/
Neuron::Dendrite &Neuron::get_dendrite_ref(int ind) {
    if (ind < 0 || ind > dendrite.size())
        throw runtime_error("Neuron::Dendrite &Neuron::get_dendrite_ref(): out of dendrites");
    return dendrite[ind];
}
```