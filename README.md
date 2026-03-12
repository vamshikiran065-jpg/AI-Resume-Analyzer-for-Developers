# AI-Resume-Analyzer-for-Developers
import { useState } from "react";
import { motion, AnimatePresence } from "framer-motion";
import { Terminal, RotateCcw } from "lucide-react";
import ResumeDropzone from "@/components/ResumeDropzone";
import PasteResumeInput from "@/components/PasteResumeInput";
import AnalysisResults, { type AnalysisData } from "@/components/AnalysisResults";
import { analyzeResume } from "@/lib/analyzeResume";
import { Button } from "@/components/ui/button";

const Index = () => {
  const [analysisData, setAnalysisData] = useState<AnalysisData | null>(null);
  const [isAnalyzing, setIsAnalyzing] = useState(false);
  const [fileName, setFileName] = useState<string | null>(null);

  const handleAnalyze = (text: string, name?: string) => {
    setIsAnalyzing(true);
    setFileName(name ?? "Pasted text");
    // Simulate brief analysis delay for UX
    setTimeout(() => {
      const result = analyzeResume(text);
      setAnalysisData(result);
      setIsAnalyzing(false);
    }, 1500);
  };

  const handleReset = () => {
    setAnalysisData(null);
    setFileName(null);
  };

  return (
    <div className="min-h-screen bg-background grid-pattern">
      {/* Background glow effects */}
      <div className="fixed inset-0 pointer-events-none">
        <div className="absolute top-0 left-1/4 w-96 h-96 bg-primary/5 rounded-full blur-3xl" />
        <div className="absolute bottom-0 right-1/4 w-96 h-96 bg-accent/5 rounded-full blur-3xl" />
      </div>

      <div className="relative z-10 max-w-3xl mx-auto px-6 py-16">
        {/* Header */}
        <motion.header
          initial={{ opacity: 0, y: -20 }}
          animate={{ opacity: 1, y: 0 }}
          transition={{ duration: 0.6 }}
          className="text-center mb-12"
        >
          <div className="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-primary/10 border border-primary/20 mb-6">
            <Terminal className="w-3.5 h-3.5 text-primary" />
            <span className="font-display text-xs text-primary tracking-wider">
              RESUME ANALYZER v1.0
            </span>
          </div>

          <h1 className="font-display text-4xl md:text-5xl font-bold mb-4 tracking-tight">
            <span className="text-gradient">AI Resume</span>{" "}
            <span className="text-foreground">Analyzer</span>
          </h1>
          <p className="text-muted-foreground text-base max-w-md mx-auto">
            Upload your developer resume and get instant scoring, skill detection, and actionable feedback.
          </p>
        </motion.header>

        {/* Main Content */}
        <AnimatePresence mode="wait">
          {!analysisData ? (
            <motion.div
              key="upload"
              initial={{ opacity: 0 }}
              animate={{ opacity: 1 }}
              exit={{ opacity: 0, y: -20 }}
              className="space-y-6"
            >
              <ResumeDropzone
                onFileAccepted={(text, name) => handleAnalyze(text, name)}
                isAnalyzing={isAnalyzing}
              />
              <div className="flex items-center gap-3">
                <div className="flex-1 h-px bg-border" />
                <span className="text-xs text-muted-foreground font-display">OR</span>
                <div className="flex-1 h-px bg-border" />
              </div>
              <PasteResumeInput
                onSubmit={(text) => handleAnalyze(text)}
                isAnalyzing={isAnalyzing}
              />
            </motion.div>
          ) : (
            <motion.div
              key="results"
              initial={{ opacity: 0 }}
              animate={{ opacity: 1 }}
              exit={{ opacity: 0 }}
            >
              <div className="flex items-center justify-between mb-6">
                <div>
                  <p className="font-display text-xs text-muted-foreground uppercase tracking-wider">
                    Analysis for
                  </p>
                  <p className="font-display text-sm text-primary">{fileName}</p>
                </div>
                <Button
                  variant="outline"
                  size="sm"
                  onClick={handleReset}
                  className="font-display text-xs border-border hover:border-primary/50 hover:text-primary"
                >
                  <RotateCcw className="w-3 h-3 mr-1.5" />
                  New Analysis
                </Button>
              </div>
              <AnalysisResults data={analysisData} />
            </motion.div>
          )}
        </AnimatePresence>

        {/* Footer */}
        <motion.footer
          initial={{ opacity: 0 }}
          animate={{ opacity: 1 }}
          transition={{ delay: 0.8 }}
          className="text-center mt-16"
        >
          <p className="text-xs text-muted-foreground font-display">
            Built for developers · Privacy-first · All analysis runs locally
          </p>
        </motion.footer>
      </div>
    </div>
  );
};

export default Index;
