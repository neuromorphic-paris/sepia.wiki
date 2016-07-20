In header [&lt;opalKellyAtisSepia.hpp&gt;](../blob/master/source/opalKellyAtisSepia.hpp).

`opalKellyAtisSepia::Camera` represents an ATIS connected to an Opal Kelly board. It is an abstract class, meant as a generic pointer to a specialized camera. It also holds static functions. It inherits [[sepia::Camera]].

```cpp
namespace opalKellyAtisSepia {
    class Camera : public virtual sepia::Camera {
        public:
            /// availableSerials returns a set of ports in which an Opal Kelly ATIS is connected.
            static const std::unordered_set<std::string> availableSerials() {
                auto opalKellyFrontPanel = OpalKellyLegacy::okCFrontPanel();
                auto serials = std::unordered_set<std::string>();
                for (auto deviceIndex = 0; deviceIndex < opalKellyFrontPanel.GetDeviceCount(); ++deviceIndex) {
                    serials.insert(opalKellyFrontPanel.GetDeviceListSerial(deviceIndex));
                }
                return serials;
            }

            /// defaultParameter returns the default parameter used by the Opal Kelly ATIS.
            /// Call clone() on this parameter to generate a editable copy.
            static const sepia::Parameter& defaultParameter() {
                return *defaultParameterTemplate;
            }

            /// size returns the full sensor size.
            static const std::pair<std::size_t, std::size_t> size;

            Camera();

            /// trigger sends a trigger signal to the camera.
            /// With default settings, this signal will trigger a change detection on every pixel.
            virtual void trigger() = 0;

            /// configuration contains the settings for the digital-to-analog converters on the FPGA.
            static const std::unordered_map<
                std::string, std::unordered_map<
                    std::string, std::unordered_map<
                        std::string, uint32_t>>> configuration;

            /// defaultParameter contains a unique pointer to the default parameter.
            static std::unique_ptr<sepia::Parameter> defaultParameterTemplate;
    };
}
```

SpecialisedCamera represents a template-specialized ATIS connected to an Opal Kelly board.

```cpp
namespace opalKellyAtisSepia {
    template <typename HandleEvent, typename HandleException>
    class SpecialisedCamera : public virtual Camera, public sepia::SpecialisedCamera<HandleEvent, HandleException>
        public:
            SpecialisedCamera<HandleEvent, HandleException>(
                HandleEvent handleEvent,
                HandleException handleException,
                std::unique_ptr<sepia::UnvalidatedParameter> unvalidatedParameter = sepia::make_unique<sepia::UnvalidatedParameter>(std::string()),
                std::size_t fifoSize = 1 << 24,
                std::string serial = std::string(),
                std::chrono::milliseconds sleepDuration = std::chrono::milliseconds(10),
                Expand expand = Expand()
            );
    };
}
```

- The statement `handleEvent(event)`, where `event` is a `sepia::Event`, must be valid.
- The statement `handleException(exception)`, is exception a `std::exception_ptr`, must be valid.
- `unvalidatedParameter` defines parameters to override default values. See [[Advanced ATIS setup]] for details.
- `fifoSize` is the size of the circular FIFO held by the camera.
- `serial` is a target serial to connect to.
- `sleepDuration` is the idle time after an unsuccessful ATIS polling.
- `expand` is used to turn bytes into events. Pass `Expand(timestampOffset)` to the constructor to use `timestampOffset` as the initial timestamp for the read file. See [[opalKellyAtisSepia::Expand]] for details.

`opalKellyAtisSepia::make_camera` can be used to create an `opalKellyAtisSepia::Camera` from functors:

```cpp
auto camera = opalKellyAtisSepia::make_camera(
    [](sepia::Event event) {
        // do something with event
    },
    [](std::exception_ptr exception) {
        // do something with exception
    }
);
```