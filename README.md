//
// AdaptiveQueryPlanner.swift
// Simulates a simple SQL-like query planner that chooses join orders based on
// cost estimates and adapts its statistics after observing actual execution times.
// Swift 5+
//

import Foundation

// Lightweight table metadata
struct Table {
    let name: String
    var rowCount: Int
    var avgRowSize: Int
    var indexedCols: Set<String>
}

// Simple in-memory representation of a query: join between tables with predicates
struct Query {
    let from: [String] // table names
    let predicates: [(String, String, String)] // (table,col,value) for selectivity estimates
}

// Execution plan node
indirect enum Plan {
    case scan(table: String)
    case indexScan(table: String, col: String)
    case hashJoin(left: Plan, right: Plan, leftJoinCol: String, rightJoinCol: String)
    case nestedLoopJoin(left: Plan, right: Plan, leftJoinCol: String, rightJoinCol: String)
    
    func pretty(_ indent: String = "") -> String {
        switch self {
            case .scan(let t): return "\(indent)Scan(\(t))"
            case .indexScan(let t, let c): return "\(indent)IndexScan(\(t).\(c))"
            case .hashJoin(let l, let r, let lc, let rc):
                return "\(indent)HashJoin(lc:\(lc), rc:\(rc))\n\(l.pretty(indent + "  "))\n\(r.pretty(indent + "  "))"
            case .nestedLoopJoin(let l, let r, let lc, let rc):
                return "\(indent)NestedLoopJoin(lc:\(lc), rc:\(rc))\n\(l.pretty(indent + "  "))\n\(r.pretty(indent + "  "))"
        }
    }
}

// Planner with adaptive stats
class AdaptivePlanner {
    var tables: [String: Table]
    // observed execution time multipliers for plan operator types (initially 1.0)
    var operatorCostFactors: [String: Double] = ["scan":1.0, "indexScan":0.8, "hashJoin":1.0, "nestedLoopJoin":3.0]
    
    init(tables: [Table]) {
        self.tables = Dictionary(uniqueKeysWithValues: tables.map { ($0.name, $0) })
    }
    
    // estimate rows after predicate (very naive)
    func estimateSelectivity(table: String, predicates: [(String,String,String)]) -> Int {
        let base = tables[table]?.rowCount ?? 1000
        // each predicate reduces by factor 10 as demo
        let sel = pow(10.0, -Double(predicates.count))
        return max(1, Int(Double(base) * sel))
    }
    
    // simple cost model: cost proportional to rows processed * factor
    func costOfScan(table: String) -> Double {
        let rows = tables[table]?.rowCount ?? 1000
        return Double(rows) * operatorCostFactors["scan"]!
    }
    func costOfIndexScan(table: String, col: String) -> Double {
        let rows = max(1, (tables[table]?.rowCount ?? 1000) / 10)
        return Double(rows) * operatorCostFactors["indexScan"]!
    }
    func costOfHashJoin(leftRows: Int, rightRows: Int) -> Double {
        return (Double(leftRows + rightRows) * operatorCostFactors["hashJoin"]!)
    }
    func costOfNestedLoop(leftRows: Int, rightRows: Int) -> Double {
        return (Double(leftRows) * Double(rightRows)) * operatorCostFactors["nestedLoopJoin"]!
    }
    
    // produce a plan by trying two join orders for demonstration and picking cheapest
    func planFor(query: Query) -> Plan {
        // only handle two-table joins for this demo (or chain)
        if query.from.count == 1 {
            let t = query.from[0]
            // if indexed predicate exists choose index scan
            if let idx = tables[t]?.indexedCols.first {
                return .indexScan(table: t, col: idx)
            } else { return .scan(table: t) }
        } else if query.from.count == 2 {
            let a = query.from[0], b = query.from[1]
            // estimate row counts after predicates
            let ra = tables[a]!.rowCount
            let rb = tables[b]!.rowCount
            // Try hash join
            let costHash = costOfHashJoin(leftRows: ra, rightRows: rb)
            // Try nested loop
            let costNL = costOfNestedLoop(leftRows: ra, rightRows: rb)
            if costHash <= costNL {
                return .hashJoin(left: .scan(table: a), right: .scan(table: b), leftJoinCol: "id", rightJoinCol: "fk")
            } else {
                return .nestedLoopJoin(left: .scan(table: a), right: .scan(table: b), leftJoinCol: "id", rightJoinCol: "fk")
            }
        } else {
            // chain greedily
            var plan: Plan = .scan(table: query.from[0])
            for idx in 1..<query.from.count {
                let t = query.from[idx]
                plan = .hashJoin(left: plan, right: .scan(table: t), leftJoinCol: "id", rightJoinCol: "fk")
            }
            return plan
        }
    }
    
    // simulate execution and observe actual cost -> adapt operatorCostFactors
    func execute(plan: Plan) -> Double {
        // simulate "actual" time using random noise around estimated cost
        let est = estimatedCost(of: plan)
        // simulate measurement
        let actual = est * (0.8 + Double.random(in: 0...0.8))
        // update cost factors by operator types observed within plan
        var ops = collectOperators(plan: plan)
        for op in ops {
            let prev = operatorCostFactors[op] ?? 1.0
            // tiny online updating: move prev toward ratio actual/est (smoothed)
            let ratio = actual / max(1.0, est)
            operatorCostFactors[op] = prev * 0.9 + 0.1 * ratio
        }
        return actual
    }
    
    func collectOperators(plan: Plan) -> [String] {
        switch plan {
            case .scan: return ["scan"]
            case .indexScan: return ["indexScan"]
            case .hashJoin(let l, let r, _, _):
                return ["hashJoin"] + collectOperators(plan: l) + collectOperators(plan: r)
            case .nestedLoopJoin(let l, let r, _, _):
                return ["nestedLoopJoin"] + collectOperators(plan: l) + collectOperators(plan: r)
        }
    }
    
    func estimatedCost(of plan: Plan) -> Double {
        switch plan {
            case .scan(let t): return costOfScan(table: t)
            case .indexScan(let t, let c): return costOfIndexScan(table: t, col: c)
            case .hashJoin(let l, let r, _, _):
                // estimate rows as sum of child rows
                return estimatedCost(of: l) + estimatedCost(of: r) + 0.1 * (estimatedRows(of: l) + estimatedRows(of: r))
            case .nestedLoopJoin(let l, let r, _, _):
                return estimatedCost(of: l) + estimatedCost(of: r) + 1.0 * (Double(estimatedRows(of: l)) * Double(estimatedRows(of: r)))
        }
    }
    
    func estimatedRows(of plan: Plan) -> Int {
        switch plan {
            case .scan(let t): return tables[t]?.rowCount ?? 1000
            case .indexScan(let t, _): return max(1, (tables[t]?.rowCount ?? 1000)/10)
            case .hashJoin(let l, let r, _, _): return max(1, estimatedRows(of: l)/2 + estimatedRows(of: r)/2)
            case .nestedLoopJoin(let l, let r, _, _): return max(1, estimatedRows(of: l)) // naive
        }
    }
}

// ==================================
// Demo usage
// ==================================
func demoAdaptiveQueryPlanner() {
    print("=== Adaptive Query Planner Demo ===")
    let tables = [
        Table(name: "users", rowCount: 100000, avgRowSize: 200, indexedCols: ["id","email"]),
        Table(name: "orders", rowCount: 500000, avgRowSize: 300, indexedCols: ["id","user_id"]),
        Table(name: "items", rowCount: 200000, avgRowSize: 150, indexedCols: ["id"])
    ]
    let planner = AdaptivePlanner(tables: tables)
    let q1 = Query(from: ["users","orders"], predicates: [])
    for round in 1...10 {
        let plan = planner.planFor(query: q1)
        let est = planner.estimatedCost(of: plan)
        let act = planner.execute(plan: plan)
        print("Round \(round): chosen plan:\n\(plan.pretty())\n estimated cost: \(String(format: "%.2f", est)) -> actual: \(String(format: "%.2f", act))")
        print("Updated operator cost factors:", planner.operatorCostFactors)
    }
}

demoAdaptiveQueryPlanner()
