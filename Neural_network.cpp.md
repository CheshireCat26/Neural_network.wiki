```cpp
#include "Neural_network.h"
#include <stdexcept>

using namespace std;

//Устанавливает во все входные нейроны значения из inputs
void Neural_network::set_inputs(std::vector<float> inputs)
{
    if (inputs.size() != inNeurons.size() - 1)//Первый входной нейрон - bias
        throw runtime_error("Neural_network::set_inputs(): inputs.size() != inNeurons.size()");

    for (int i{1}; i < inNeurons.size(); i++)
        inNeurons[i]->set_value(inputs[i - 1]);
}

/*Получаем ответ от нейронной сети опрашивая выходные нейроны. Они опрашивают дендриты, которые опрашивают нейроны, к которым они прикреплены, и так далее. Таки образом опрашиваеся вся сеть.*/
vector<float> Neural_network::test(const vector<float> &in)
{
    set_inputs(in);
    vector<float> out(outNeurons.size());
    for (int i{0}; i < outNeurons.size(); i++)
        out[i] = outNeurons[i]->get_axon_value();

    return out;
}

int Neural_network::size() const
{
    return hidNeurons.size() + 2;
}

/*При создании сети во входной слой помещается bias*/
Neural_network::Neural_network()
{
    inNeurons.emplace_back(new Bias_neuron());
}

int Neural_network::hidden_layer_size(int ind_layer) const {
    if (ind_layer < 0 || ind_layer >= hidNeurons.size())
        throw runtime_error("Neural_network::hidden_layer_size(): out of hidden layers");
    return hidNeurons[ind_layer].size();
}

void Neural_network::add_input_neuron(const Neural_network::Input_neuron& inputNeuron) {
    inNeurons.emplace_back(new Input_neuron(inputNeuron));
}
/*Если скрытого слоя, в который добавляется нейрон нет и он следующий за существующим скрытм слоем или это слой с индексом 0, то создается новый слой и в него помещается bias */
void Neural_network::add_hidden_neuron(int ind_layer, const Neuron& neuron) {
    if (ind_layer < 0 || ind_layer > hidNeurons.size())
        throw runtime_error("Neural_network::add_hidden_neuron(): out of hidden layers");
    if (ind_layer == hidNeurons.size())
    {
        hidNeurons.emplace_back(vector<Neuron*>());
        hidNeurons[ind_layer].emplace_back(new Bias_neuron());
    }

    hidNeurons[ind_layer].emplace_back(new Neuron(neuron));
}

void Neural_network::add_out_neuron(const Neuron& neuron) {
    outNeurons.emplace_back(new Neuron(neuron));
}

Neural_network::Input_neuron &Neural_network::get_input_neuron_ref(int ind) {
    if (ind < 0 || ind >= inNeurons.size())
        throw runtime_error("Neural_network::get_input_neuron_ref(): out of input neurons");
    return *inNeurons[ind];
}

Neuron &Neural_network::get_hid_neuron_ref(int ind_lay, int ind_n) {
    if (ind_lay < 0 || ind_lay >= hidNeurons.size())
        throw runtime_error("Neural_network::get_hid_neuron_ref(): out of hidden layers");
    if (ind_n < 0 || ind_n >= hidNeurons[ind_lay].size())
        throw runtime_error("Neural_network::get_hid_neuron_ref(): out of hidden neurons");
    return *hidNeurons[ind_lay][ind_n];
}

Neuron &Neural_network::get_out_neuron_ref(int ind) {
    if (ind < 0 || ind >= outNeurons.size())
        throw runtime_error("Neural_network::get_out_neuron_ref(): out of out neurons");
    return *outNeurons[ind];
}
/*Удаляем все нейроны из сети*/
Neural_network::~Neural_network() {
    for (int i{0}; i < inNeurons.size(); i++)
        delete inNeurons[i];
    for (int i{0}; i < outNeurons.size(); i++)
        delete outNeurons[i];
    for (int i{0}; i < hidNeurons.size(); i++)
        for (int j{0}; j < hidNeurons[i].size(); j++)
            delete hidNeurons[i][j];
}

Neural_network::Input_neuron::Input_neuron(const Neural_network::Input_neuron &inputNeuron)  : Neuron(inputNeuron) {
    value = inputNeuron.value;
}

Neural_network::Input_neuron &Neural_network::Input_neuron::operator=(const Neural_network::Input_neuron &inputNeuron) {
    value = inputNeuron.value;
}
```