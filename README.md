# Probabilistic_and.py
# probabilistic_and.py
import random

def probabilistic_and(pA, pB):
    """
    Simulate a probabilistic AND gate.
    Inputs:
        pA: Probability that input A is 1
        pB: Probability that input B is 1
    Returns:
        Probability of output being 1
    """
    return pA * pB

def measure(prob):
    """
    Perform a single measurement based on probability.
    Returns 1 with probability 'prob', else 0.
    """
    return 1 if random.random() < prob else 0

# Example usage
if __name__ == "__main__":
    A = 0.6
    B = 0.7
    output_prob = probabilistic_and(A, B)
    output_measured = measure(output_prob)

    print(f"Input probabilities: A={A}, B={B}")
    print(f"Output probability: {output_prob:.2f}")
    print(f"Measured output (0 or 1): {output_measured}")
