#### Learning to use Wasabi

http://wasabi.software-lab.org/

function runWasm() {
    outputArea.value = "";
    Wasabi.analysis = {}

    Wasabi.analysis.call_pre = function (location, func, args) {
    print(`call to function #${func} with arguments ${JSON.stringify(args)}`);
    };

    eval(analysisArea.value);
    const imports = { env: { print } };
    WebAssembly.instantiateStreaming(fetch("/program.wasm"), imports).then(
        result => result.instance.exports.main());
}

https://github.com/danleh/wasabi/tree/master/analyses



