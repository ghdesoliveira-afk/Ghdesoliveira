import { motion } from "framer-motion";
import { Card, CardContent } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { Phone, Settings, Zap, ShieldCheck, Wrench, Cpu } from "lucide-react";

export default function GustavoAutomacaoIndustrial() {
  return (
    <div className="min-h-screen bg-zinc-950 text-white">
      {/* Hero Section */}
      <section className="px-6 py-24 text-center bg-gradient-to-b from-zinc-950 to-zinc-900">
        <motion.h1
          initial={{ opacity: 0, y: -20 }}
          animate={{ opacity: 1, y: 0 }}
          transition={{ duration: 0.6 }}
          className="text-4xl md:text-6xl font-bold mb-6 text-orange-500"
        >
          Gustavo Oliveira Automação Industrial
        </motion.h1>
        <p className="text-lg md:text-xl max-w-2xl mx-auto mb-8 text-zinc-300">
          Especialista em montagem de painéis elétricos, projetos,
          parametrização e modernização industrial.
        </p>
        <a href="https://wa.me/5515998296806" target="_blank">
          <Button className="text-lg px-8 py-6 rounded-2xl bg-orange-500 hover:bg-orange-600 shadow-xl">
            <Phone className="mr-2" /> Falar no WhatsApp
          </Button>
        </a>
      </section>

      {/* Serviços */}
      <section className="px-6 py-20 max-w-6xl mx-auto grid md:grid-cols-3 gap-8">
        <Card className="rounded-2xl bg-zinc-900 shadow-2xl border border-zinc-800">
          <CardContent className="p-6">
            <Settings className="mb-4 text-orange-500" size={40} />
            <h3 className="text-xl font-semibold mb-2">Montagem de Painéis</h3>
            <p className="text-zinc-400">
              Montagem organizada, identificação técnica, padrão industrial
              e acabamento profissional.
            </p>
          </CardContent>
        </Card>

        <Card className="rounded-2xl bg-zinc-900 shadow-2xl border border-zinc-800">
          <CardContent className="p-6">
            <Cpu className="mb-4 text-orange-500" size={40} />
            <h3 className="text-xl font-semibold mb-2">Projetos e Diagramas</h3>
            <p className="text-zinc-400">
              Desenvolvimento de diagramas elétricos completos e
              documentação técnica para sua indústria.
            </p>
          </CardContent>
        </Card>

        <Card className="rounded-2xl bg-zinc-900 shadow-2xl border border-zinc-800">
          <CardContent className="p-6">
            <Wrench className="mb-4 text-orange-500" size={40} />
            <h3 className="text-xl font-semibold mb-2">Retrofit e Manutenção</h3>
            <p className="text-zinc-400">
              Modernização de máquinas, melhorias de segurança e aumento
              de eficiência produtiva.
            </p>
          </CardContent>
        </Card>
      </section>

      {/* Diferenciais */}
      <section className="px-6 py-24 bg-zinc-900 text-center">
        <h2 className="text-3xl font-bold mb-10 text-orange-500">
          Por que contratar meus serviços?
        </h2>
        <div className="max-w-3xl mx-auto text-lg space-y-4 text-zinc-300">
          <p>✔ Experiência prática em ambiente industrial pesado</p>
          <p>✔ Organização, padronização e segurança elétrica</p>
          <p>✔ Compromisso com prazo, qualidade e resultado</p>
          <p>✔ Atendimento em Campinas e região</p>
        </div>
      </section>

      {/* CTA Final */}
      <section className="px-6 py-24 text-center bg-orange-500 text-zinc-950">
        <h2 className="text-3xl md:text-4xl font-bold mb-6">
          Precisa montar ou modernizar seu painel elétrico?
        </h2>
        <p className="mb-8 text-lg">
          Solicite um orçamento agora mesmo.
        </p>
        <a href="https://wa.me/5515998296806" target="_blank">
          <Button className="text-lg px-8 py-6 rounded-2xl bg-zinc-950 text-white hover:bg-black">
            Solicitar Orçamento
          </Button>
        </a>
      </section>

      {/* Footer */}
      <footer className="text-center py-8 text-sm text-zinc-500 bg-zinc-950">
        © {new Date().getFullYear()} Gustavo Oliveira - Automação Industrial | Campinas - SP
      </footer>
    </div>
  );
}
índex.html
