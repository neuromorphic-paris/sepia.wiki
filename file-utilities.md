

std::unique_ptr<std::ofstream> filename_to_ofstream(const std::string& filename);

std::unique_ptr<std::ifstream> filename_to_ifstream(const std::string& filename);

std::string dirname(const std::string& path);

template <typename Iterator> 
std::string join(Iterator begin, Iterator end);

std::string join(std::initializer_list<std::string> components);

header read_header(std::istream& event_stream);

header read_header(std::unique_ptr<std::istream> event_stream);