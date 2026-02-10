
# Workflow Evaluation Dataset Protocol

## Dataset Files (in evaluation_datasets/ folder)
- `workflow_test_cases.csv`: Main evaluation dataset with positive examples
- `negative_examples.csv`: Incorrect workflow patterns for testing robustness
- `workflow_metadata.csv`: Dataset statistics and summary

## Column Descriptions

### Main Test Cases (workflow_test_cases.csv)
- `case_id`: Unique identifier for each test case
- `workflow_category`: Real category from your Neo4j KG (not hardcoded)
- `complexity`: Simple, Medium, Complex, or Expert
- `current_step`: Current workflow step
- `expected_next_step`: Correct next step in workflow
- `alternative_tools`: Other tools that could be used
- `confidence_level`: Confidence based on workflow position (0.7-0.95)

### Negative Examples (negative_examples.csv)
- `error_type`: reversed_workflow or wrong_category
- `incorrect_next_step`: Wrong next step for testing

## Usage for GNN Approach
1. Use `current_step` and `expected_next_step` as edge prediction tasks
2. Test on negative examples to ensure model doesn't predict wrong transitions
3. Evaluate by category and complexity separately

## Usage for Symbolic Approach
1. Convert patterns to IF-THEN rules: IF current_step AND category THEN expected_next_step
2. Test rule coverage across different complexity levels
3. Evaluate precision/recall on negative examples

## Key Improvements
- Uses real categories from your KG (not hardcoded)
- Uses STEP_FEEDS_INTO relationship (as you specified)
- All outputs saved to evaluation_datasets/ folder
- Based on actual workflow structure, not synthetic examples

## Evaluation Metrics
- Accuracy: Correct predictions / Total predictions
- Category-specific performance: How well does each approach work per category?
- Complexity scaling: Does performance change with workflow complexity?
- Negative example rejection: Can approaches identify incorrect workflows?
