## 11/30th
1. Showed promising results with modified client version
* Main enhancement is to send multiple tar files to a profiling server without waiting.

2. Issues
* Suddenly the frequency of profiling crashes are reduced
* mixed TVM codes issues were disappeared 

### Checklist
* [ ] Performance breakdown to understand big performance enhancement with modified client version

* [ ] Check whether profiling server actually reuse CUDA context or not. With `nvidia-smi`, new python process showed up and disappear, which means the profiling server is restarted. 

* [ ] Long-lived profiling server vs TVM profile server with a modified client version
- How does it work with multiple profile servers?

* [ ] GPU memory management with MPS and without MPS
- With MPS, without enough GPU memory, MPS server was crashed while without MPS, it returns error messages that said there is no enough GPU memory
- How does it work with multiple profile servers?

