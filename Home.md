# Önemli Notlar
## run arbitrary instruction:
https://five-embeddev.com/riscv-debug-spec/v0.13-release/debug_module.html#:~:text=Provide%20a%20Program%20Buffer%20to%20force%20the%20hart%20to%20execute%20arbitrary%20instructions.

https://riscv.org/wp-content/uploads/2019/03/riscv-debug-release.pdf
## `csr_t::verify_permission`'ın, yazılabilirlik için neden sadece `csr[11:10]` alanını kontrol ettiği
![image](https://github.com/farukyld/spike-cosim/assets/120921965/d0b13269-b3da-4bfc-9a9e-ffc92175bb6b)
riscv privileged isa spec. versiyon 20211203 sayfa 6 (pdf'te 20) ilk paragraf
## csr mip'te `backdoor_write`
![image](https://github.com/farukyld/spike-cosim/assets/120921965/b51e10b3-5106-46bb-828f-b411fafb1036)
## spike dokümantasyon https://github.com/poweihuang17/Documentation_Spike
## mevcut cosim önerileri:
- https://github.com/riscv-software-src/riscv-isa-sim/issues/911
- https://github.com/lowRISC/ibex/issues/1357

