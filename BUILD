
cc_library(
	name = "nudny-nrl",
	srcs = [
		"src/nrl/network.cpp",
		"src/nrl/tensor.cpp",
	],
	hdrs = [
		"include/nudny/nrl/network.hpp",
		"include/nudny/nrl/neuron.hpp",
		"include/nudny/nrl.hpp",
		"include/nudny/nrl/tensor.hpp",
	],
	includes = [
		"include",
	],
	visibility = [
		"//visibility:public",
	],
	deps = [ 
		"@nlohmann_json//:json",
	],
)

cc_test(
	name = "nudny-nrl-test",
	includes = ["test/include"],
	srcs = glob([
		"test/include/nudny/nrl/tensor_test.hpp",
		"test/src/nudny/nrl/tensor_test.cpp"
	]),
	copts = [
		"-Wall",
		"-Wextra",
		"-Wpedantic",
	],
	deps = [
		":nudny-nrl",
		"@googletest//:gtest_main",
		"@nlohmann_json//:json",
	],
)

cc_binary(
	name = "app",
	srcs = [ "src/main.cpp"	],
	deps = [ 
		":nudny-nrl",
		"@nlohmann_json//:json"
	],
)
