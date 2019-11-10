```cpp
class Neuron
{

public:

    /* Выходная часть нейрона. Через него нужно получать значение нейрона. Axon запрашивает значение у нейрона и обрабатывает его функцией активации.*/
    class Axon{
    public:
        /*Возвращает значение нейрона, обработаное функией активации. Здесь фукнция актиации - сигмоида*/
        virtual float getSignal() const;
        /* Содержит указатель на нейрон, которому пренадлежит */
        Neuron *ownerNeuron;

        void set_input(bool b) { input = b; }
        bool get_input() const { return input; }
    private:
        /* Аксон может принадлежать входному нейрону, тогда он не должен использовать функцию активации и просто передавать сигнал. !Это костыль.! */
        bool input = false;
    };

    /* Дендрит - это входная часть нейрона. Он запрашивет у аксона, к которому присоединен, его значение и передает нейрону.*/
    class Dendrite{
    public:
        /*Вес дендрита*/
        float weight;
        /*Указатель на аксон, к которому присоединен дендрит*/
        Axon *inputAkson;

        Dendrite(float weight, Axon& inAxon) : weight{weight}, inputAkson{&inAxon} {}
        Dendrite() : weight{0}, inputAkson{nullptr} {}
    };
    /*Конструктор копирования*/
    Neuron(const Neuron &neuron);
    Neuron();
    explicit Neuron(const std::vector<Dendrite>& dendrites);

    /*Возвращает значение аксона*/
    float get_axon_value() const { return axon.getSignal(); }
    Axon& get_axon_ref() { return axon; }
    Dendrite& get_dendrite_ref(int ind);
    /*Оператор копирования*/
    Neuron& operator=(const Neuron& neuron);
private:
    /*Основное действие нейрона. Складывает значение всех входов*/
    virtual float sum_function() const;
    /*Множество входов*/
    std::vector<Dendrite> dendrite;
    /*Один выход*/
    Axon axon{};
};
```